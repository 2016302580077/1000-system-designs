# 001 · 权限系统设计

[返回总目录](../README.md) · [基础模型](#rbac) · [门店与租户](#scope) · [接口与时序](#api) · [缓存](#cache) · [并发撤权](#race) · [验证清单](#tests)

张三在一家连锁商家兼职做全国客服，同时是上海店长。客服能查全国订单，店长能给自己门店的订单退款。张三打开一笔北京订单时，详情应该能看，退款应该被拒绝。

如果系统先把张三的权限合并成「查看、退款」，再把门店合并成「全国」，就会错误地允许北京退款。本文从五张表开始，逐步解决这个问题。

## 1. 先明确业务规则

| 操作 | 张三 · 全国客服兼上海店长 | 李四 · 上海店长 | 王五 · 全国客服 |
| --- | :---: | :---: | :---: |
| 查看上海订单 | 允许 | 允许 | 允许 |
| 查看北京订单 | 允许 | 拒绝 | 允许 |
| 退款上海订单 | 允许 | 允许 | 拒绝 |
| 退款北京订单 | 拒绝 | 拒绝 | 拒绝 |
| 查看另一家商家的订单 | 拒绝 | 拒绝 | 拒绝 |

这里的「全国」仅限当前商家的全部门店。本文采用允许式授权，默认拒绝。有效授权可以叠加，暂不引入显式拒绝规则。账号或成员被禁用、商家被冻结时，全部授权失效。

<a id="rbac"></a>
## 2. 从 RBAC 的五张表开始

假设有 1 万名客服。给所有客服新增「查看物流」权限时，只需为客服角色增加一条权限关联。员工转岗时，只改员工与角色的关系。角色把人员变动与岗位职责变动分开了。

一个用户可以兼任多个角色，一个角色也可以分配给多个用户。角色和权限同样是多对多，两组关系各需要一张关联表。

| 表 | 关键字段与约束 | 一条记录的含义 |
| --- | --- | --- |
| account | user_id 主键，username，status | 1 是张三 |
| role | role_id 主键，name 唯一，status | 101 是店长，103 是客服 |
| permission | code 主键，name，status | order:refund 表示订单退款 |
| user_role | 联合主键 (user_id, role_id) | (1, 101) 表示张三担任店长 |
| role_perm | 联合主键 (role_id, code) | (101, order:refund) 表示店长可以退款 |

两张关联表的列分别外键引用对应实体的主键。基础模型只回答「是否具备某项功能」。先用下面的 SQL 看清关系，下一节再加入门店范围。

~~~sql
-- 单商家入门示例。以下语句依次演示兼任、查询和撤销。
INSERT INTO user_role (user_id, role_id) VALUES (1, 103), (1, 101);

SELECT DISTINCT rp.code
FROM user_role ur
JOIN account a ON a.user_id = ur.user_id
JOIN role r ON r.role_id = ur.role_id
JOIN role_perm rp ON rp.role_id = r.role_id
JOIN permission p ON p.code = rp.code
WHERE ur.user_id = 1
  AND a.status = 'ACTIVE' AND r.status = 'ACTIVE' AND p.status = 'ACTIVE';

DELETE FROM user_role WHERE user_id = 1 AND role_id = 101;
~~~

撤销店长后，张三仍然能通过客服角色查看订单。若想取消**所有店长**的退款权限，操作的是 role_perm 中的 (101, order:refund)。两种操作影响的人群不同，后面的缓存失效范围也不同。

<a id="scope"></a>
## 3. 给每次角色授权绑定数据范围

多商家系统先把登录账号映射为当前商家的成员，再把基础模型的 user_role 扩展为 grant_scope。两者是前后两个设计阶段，生产环境只维护一份授权关系。

![多租户权限模型，成员、角色、范围通过 grant_scope 关联](images/ER.png)

下表中的 T 表示 tenant_id。假设门店表 store 的主键是 (T, store_id)，订单表 orders 的主键是 (T, order_id)，订单保存实际归属的 store_id。

| 表 | 主键与关键约束 | 读写用途 |
| --- | --- | --- |
| account | user_id，status | 全局登录身份 |
| tenant | T，status，authz_rev | 商家状态和授权版本，初始版本为 1 |
| member | (T, member_id)，唯一 (T, user_id)，外键 user_id → account | 同一账号在不同商家独立任职，按 (user_id, T) 查商家列表 |
| role | (T, role_id)，唯一 (T, name)，status | 商家自定义角色 |
| permission | code，status | 平台维护的全局权限字典 |
| role_perm | (T, role_id, code) | 角色权限集合，反查建索引 (T, code, role_id) |
| scope | (T, scope_id)，scope_type，store_id | ALL 覆盖本商家，STORE 绑定单店 |
| grant_scope | (T, member_id, role_id, scope_id)，start_at，expire_at，granted_by | 每行一次授权，反查建索引 (T, role_id, member_id) |

**数据库约束。** grant_scope 分别用带 T 的复合外键引用 member、role、scope。role_perm 通过 (T, role_id) 引用角色，通过 code 引用权限。scope 的 (T, store_id) 引用门店。使用 CHECK 约束 ALL 的 store_id 为空、STORE 的 store_id 非空，且到期时间为空或晚于生效时间。start_at 必填。每个角色授权可用多行覆盖多家门店。

**业务约束。** 管理员只能授予自己有权分配的角色和范围。修改共享角色时也要检查是否间接提权。回收管理员角色、禁用成员或修改角色前，在同一商家的写锁内确认操作后至少还有一名有效管理员。最后一名管理员应持有长期授权。

### 代入张三的两条授权

| 成员 | 角色 | 权限来源 | 数据范围 |
| --- | --- | --- | --- |
| 张三 | 客服 | order:read | ALL |
| 张三 | 店长 | order:read、order:refund | STORE 上海 |

判断一笔退款时，先筛出拥有 order:refund 的有效角色，只剩店长。再看店长授权能否覆盖这笔订单所属的门店。北京订单会在这里被拒绝。

### 查询订单列表

下面是使用命名参数的 SQL。服务端从已认证会话取得 user_id，校验所选商家。订单查询固定使用 order:read。门店归属取自订单记录。

~~~sql
SELECT o.order_id, o.store_id, o.amount
FROM orders o
WHERE o.tenant_id = :tenant_id
  AND EXISTS (
    SELECT 1
    FROM member m
    JOIN account a ON a.user_id = m.user_id
    JOIN tenant t ON t.tenant_id = m.tenant_id
    JOIN grant_scope g
      ON g.tenant_id = m.tenant_id AND g.member_id = m.member_id
    JOIN role r ON r.tenant_id = g.tenant_id AND r.role_id = g.role_id
    JOIN role_perm rp ON rp.tenant_id = r.tenant_id AND rp.role_id = r.role_id
    JOIN permission p ON p.code = rp.code
    JOIN scope s ON s.tenant_id = g.tenant_id AND s.scope_id = g.scope_id
    WHERE m.tenant_id = o.tenant_id AND m.user_id = :user_id
      AND a.status = 'ACTIVE' AND t.status = 'ACTIVE'
      AND m.status = 'ACTIVE' AND r.status = 'ACTIVE' AND p.status = 'ACTIVE'
      AND rp.code = 'order:read'
      AND g.start_at <= CURRENT_TIMESTAMP
      AND (g.expire_at IS NULL OR g.expire_at > CURRENT_TIMESTAMP)
      AND (s.scope_type = 'ALL'
           OR (s.scope_type = 'STORE' AND s.store_id = o.store_id))
  )
ORDER BY o.order_id DESC
LIMIT :page_size;
~~~

EXISTS 让同时命中两条授权的上海订单只出现一次。详情查询增加 order_id 条件。总数、金额汇总和导出也要先过滤数据，再聚合或分页。按商家和门店查询的订单可建 (tenant_id, store_id, order_id) 索引，结合实际执行计划验证。

扩展到部门时，可用部门祖先与后代关系表支持「本部门及下级」。仅本人范围用订单的 owner_id 判断。每种条件都保留在对应动作的授权分支内。

<a id="api"></a>
## 4. 从登录到接口鉴权

认证确认当前账号，鉴权判断该账号在当前商家能对目标资源执行哪些操作。登录后选择商家，服务端检查成员关系。切换商家时重新加载菜单和权限，清除上一商家的页面数据。

| 场景 | 调用方 | 接口 | 关键入参 | 成功结果 |
| --- | --- | --- | --- | --- |
| 选择商家 | 员工 | POST /sessions/tenant | tenantId | 绑定已校验成员的会话 |
| 展示菜单 | 前端 | GET /me/menus | 当前会话 | 可见菜单树 |
| 展示按钮 | 前端 | GET /me/permissions | 当前会话 | 功能编码集合、授权版本 |
| 查看订单 | 员工 | GET /orders/{id} | orderId | 可见订单详情 |
| 创建角色 | 管理员 | POST /roles | name、expectedRev | roleId、新版本 |
| 调整角色能力 | 管理员 | PUT /roles/{id}/permissions | codes、expectedRev | 新版本 |
| 读取成员授权 | 管理员 | GET /members/{id}/grants | memberId | 完整授权集合、当前版本 |
| 分配或回收角色 | 管理员 | PUT /members/{id}/grants | grants、expectedRev | 新集合、新版本 |
| 员工离职 | 管理员 | POST /members/{id}/disable | expectedRev | 成员禁用、新版本 |
| 发起退款 | 员工 | POST /orders/{id}/refunds | amount、Idempotency-Key | 202、refundId |
| 查询退款 | 员工 | GET /refunds/{id} | refundId | 校验关联订单可见性后返回状态 |
| 查询审计 | 授权管理员 | GET /auth-audits | targetId、时间区间 | 本商家的变更记录 |

### 4.1 菜单、按钮和服务端各管什么

menu 表保存 id、parent_id、path、permission_code、sort。前端按权限过滤叶子菜单，保留有可见子项的目录。页面可根据订单返回的 allowedActions 控制某一行的退款按钮。

即使前端显示了按钮，提交时服务端仍然重新检查。网关验证身份，拦截器从路由声明读取权限编码，业务层读取真实订单及门店。未登录返回 401，已登录但缺少操作权限返回 403。对不可见的订单详情统一返回 404，避免泄露订单是否存在。

![查询订单详情的鉴权时序](images/read.png)

### 4.2 给成员授权和撤权

假设商家当前版本为 24，客服角色为 103，店长为 101，范围 1 代表全部门店，范围 2 代表上海。以下请求用完整集合替换张三的授权，未传生效时间时默认立即生效。

~~~http
PUT /members/10086/grants
Idempotency-Key: grant-10086-001
Content-Type: application/json

{
  "expectedRev": 24,
  "grants": [
    {"roleId": 103, "scopeId": 1},
    {"roleId": 101, "scopeId": 2}
  ]
}
~~~

成功后版本为 25。撤销店长时，换一个幂等键，提交版本 25 和只含客服的集合。空数组代表回收全部授权，缺失 grants 字段应拒绝，避免误清空。

![授权替换、版本冲突及事务提交时序](images/grant.png)

权限写入统一走以下事务，要求调用者具备相应的管理权限，例如 member:grant 或 role:grant。

1. 开启事务，对当前商家的 tenant 行加排他锁。重新检查操作人状态和可授权范围。
2. 在 auth_request 中按商家、操作人和幂等键查重。相同请求返回已提交结果，同键不同路径或内容返回 409。查重先于版本检查，避免成功请求重试时被自己的版本变更拒绝。
3. 比较 expectedRev 与 authz_rev，不一致则回滚并返回 409。前端重新读取后让管理员合并修改。
4. 校验目标对象归属和管理员保留规则，按差集增删授权，更新有效期。新版本只在权限实际变更时递增。
5. 在同一事务中写入审计记录、幂等结果和变更事件。提交成功后返回新版本。成员禁用后使相关会话失效，后续请求实时检查成员状态。

| 辅助表 | 最少保存的字段 | 约束或索引 |
| --- | --- | --- |
| auth_request | tenant_id、operator_id、request_key、request_hash、response | 前三列联合唯一，请求摘要覆盖方法、路径和请求体 |
| auth_audit | id、tenant_id、operator_id、target_type、target_id、before_data、after_data、rev、created_at | 按商家、目标类型、目标 ID 和时间检索 |
| permission_event | event_id、tenant_id、rev、event_type、target_id、status、next_retry_at | event_id 唯一，按状态和下次重试时间扫描 |

例如两位管理员都打开版本 24。甲先保存并发布版本 25，乙再用版本 24 提交就会收到 409。这样乙的旧页面无法覆盖甲刚刚新增的授权。

<a id="cache"></a>
## 5. 权限读多写少，Redis 怎么用

### 5.1 先缓存计算结果

第一次请求查数据库，按动作生成可访问范围，写入 Redis。缓存未命中与已确认无权限要能区分，空结果也可以短期缓存。

~~~json
{
  "order:read": {"all": true},
  "order:refund": {"storeIds": [101]}
}
~~~

示例 Key 为 auth:{tenantId}:member:{memberId}:v{rev}。这里的 101 是门店 ID。缓存快照包含权限范围，不缓存某笔订单永久可退的结论。退款还受订单状态、已退金额等约束。

### 5.2 一万个客服共用一个角色怎么办

| 设计 | 一个成员转岗 | 角色修改 | 主要成本 |
| --- | --- | --- | --- |
| 成员最终权限快照 | 重建一人 | 受影响的成员都需重新计算 | 读快，变更后可能集中回源 |
| 拆分成员授权与角色权限 | 更新该成员的授权 | 更新共享角色权限 | 读取要组合多份数据 |

第一版使用商家版本，任何变更都会让该商家的旧快照失效。实现简单，但大型商家改一次角色可能引起大量回源。确认存在这个瓶颈后，再给成员授权、角色、范围分别增加独立版本，写入时只递增发生变化的对象版本。

- 成员缓存保存角色与范围的配对，以及有效期。
- 角色缓存保存权限编码集合，按角色 ID 批量读取。
- 范围缓存保存门店集合。只合并授予当前动作的角色所覆盖的范围。

拆分后若仍保留成员最终快照，就要校验其依赖的所有版本。仅删除一份角色缓存无法让旧的最终快照自动失效。

### 5.3 数据库已经撤权，缓存为什么还会放行

| 时刻 | 查询线程 A | 管理线程 B |
| --- | --- | --- |
| T1 | 缓存未命中，从同一数据库快照读到版本 25 和旧权限 | |
| T2 | | 回收退款权限，提交版本 26 |
| T3 | | 使旧缓存失效 |
| T4 | 将迟到的结果写入 v25 | |

使用不同版本的 Key，读取方知道当前版本为 26 后就不会命中 v25。必须从同一快照读取版本与权限，避免把旧数据标成新版本。**如果读取方仍缓存着版本 25，旧权限依旧可能被使用。**

- 普通菜单可接受短暂延迟。后台任务读取 permission_event，投递成功后标记完成，失败则退避重试。各实例订阅变更，按事件 ID 去重，版本只前进。漏掉通知时靠短期过期和重新加载恢复。
- 临时授权按左闭右开区间判断。若 10:05 到期，10:00 生成的快照最长只保留 5 分钟。待生效授权的起始时间同样限制缓存有效期，各级缓存共用原始截止时间。
- 敏感读取和退款实时检查权威状态。Redis 故障时限制回源并发，无法确认权限时拒绝敏感操作。

<a id="race"></a>
## 6. 退款和撤权同时发生，谁先算数

约定生效边界为**退款单受理事务提交**。撤权提交后，旧授权不能再创建退款单。已经受理的退款由支付流程继续处理，撤销已受理任务需要独立的业务规则。

![退款受理与撤权按同一商家版本行协调](images/refund.png)

以下方案假设授权与订单共用一个支持行锁的数据库。以 PostgreSQL 的 READ COMMITTED 为例，先取锁，再用后续语句读取有效授权。所有影响本商家授权的写路径都要遵循同一锁协议。

~~~sql
-- 退款事务
BEGIN;
SELECT authz_rev FROM tenant WHERE tenant_id = :tenant_id FOR SHARE;
SELECT store_id, paid_amount, refunded_amount, reserved_amount
FROM orders WHERE tenant_id = :tenant_id AND order_id = :order_id FOR UPDATE;
-- 重新检查账号、成员、角色、有效期和 order:refund 对实际门店的覆盖
-- 缺少权限则回滚。相同幂等请求返回已有退款单
-- 校验金额为正且不超过已付金额减已退和预占金额
-- 预占可退金额，插入退款单和退款待发事件
COMMIT;

-- 撤权事务
BEGIN;
SELECT authz_rev FROM tenant WHERE tenant_id = :tenant_id FOR UPDATE;
-- 校验管理权限、幂等键、预期版本，删除目标授权
-- 增加版本并写审计、幂等结果和变更事件
COMMIT;
~~~

- **退款先取共享锁**，撤权等待退款事务结束。退款先受理，随后撤权生效。
- **撤权先取排他锁**，退款等待撤权提交，随后读到最新权限。如果没有其他有效授权覆盖这家门店，返回 403。

退款单按 (tenant_id, order_id, request_key) 唯一，重复请求核对金额等关键参数。提交后由后台任务以退款单号作为渠道幂等键发起退款。渠道超时时先查询原单，明确成功后将预占转为已退，明确失败后释放预占。202 仅表示已受理。

全局账号禁用或平台权限点停用若也要求相同的严格顺序，需要对相关全局记录实施一致的锁协议，并固定取锁顺序。仅锁商家行覆盖不了独立修改的全局状态。

## 7. 流量上来后如何扩展

假设每秒 5 万次请求，每次判断两个动作，共 10 万次判断。若独立快照加载请求中本地缓存命中 95%，剩余请求的 Redis 命中率为 99%，按每次判断一次加载粗估，数据库每秒约回源 50 次。版本查询、敏感操作和批量失效后的重建流量另算。

| 观察到的问题 | 应对措施 | 验证指标 |
| --- | --- | --- |
| 大量请求读取同一角色 | 实例内短期缓存，批量获取角色 | 热点 Key QPS、鉴权 P99 |
| 角色变更后集中回源 | 合并同 Key 的加载请求，限制并发 | 主库 QPS、等待时间 |
| 失效通知滞后 | 事件重试、版本单调更新、过期兜底 | 最老待发事件年龄、版本差 |
| 大商家锁等待上升 | 缩短事务，外部调用移到提交后，再评估细化锁粒度 | 锁等待 P99、冲突率 |

服务拆分后，网关验证会话，权限中心管理授权，业务服务校验资源归属和业务状态。跨库 RPC 鉴权与订单写入之间仍有时间窗口。若必须维持严格撤权语义，可让同一权威服务串行登记撤权和敏感操作的受理决定，业务侧按唯一受理单幂等执行，并明确这个登记点就是受理边界。

<a id="tests"></a>
## 8. 用这些场景验收

| 用例 | 预期 |
| --- | --- |
| 张三查看北京订单，再申请退款 | 能查看，退款被拒绝 |
| 张三查看上海订单，两条角色都命中 | 订单只返回一次，汇总金额不重复 |
| 撤销上海店长，保留全国客服 | 上海订单仍可查看，退款被拒绝 |
| 将另一商家的门店范围提交给本商家角色 | 授权失败，数据库复合外键也能拦截 |
| 两位管理员同时提交同一版本的不同变更 | 一个成功，另一个返回 409 |
| 首次授权成功但响应丢失，原请求重试 | 返回原结果，版本和审计记录不重复增加 |
| 临时授权恰好到期，浏览器还显示退款按钮 | 服务端拒绝新退款 |
| 旧缓存回填、变更消息乱序 | 已切到新版本的读取方不会退回旧版本 |
| 撤权先提交，退款请求随后取得锁 | 无其他有效授权时返回 403，不创建退款单 |
| 两位管理员同时尝试移除对方 | 事务串行校验，至少保留一名有效管理员 |

**面试自测**：如果只删一条 user_role 记录，用户一定会失去退款能力吗？不一定。还需要检查其他有效角色是否对同一门店授予了退款权限，以及本次请求使用的权限版本和生效时间。

[返回总目录](../README.md)
