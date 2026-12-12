# 001 · 权限系统设计

张三是全国客服，兼任上海店长。他能查北京的订单，但只能给上海的订单退款。

| 身份 | 能做什么 | 在哪里生效 |
| --- | --- | --- |
| 客服 | 查订单 | 该商家全部门店 |
| 店长 | 查订单、退款 | 上海门店 |

如果把两行的操作和门店分别合并，张三就能给全国订单退款了。**鉴权时，操作和门店必须匹配同一条授权。**

<a id="rbac"></a>
## 角色与权限

基础 RBAC 模型有五张表。账号、角色、权限点各一张，另外两张记录它们之间的多对多关系。

| 表 | 主键 | 示例 |
| --- | --- | --- |
| account | user_id | 1 · 张三 |
| role | role_id | 101 · 店长，103 · 客服 |
| permission | code | order:read、order:refund |
| user_role | (user_id, role_id) | (1, 101) 表示张三是店长 |
| role_perm | (role_id, code) | (101, order:refund) 允许店长退款 |

张三卸任店长，删掉 user_role 里的 (1, 101)。要收回店长角色的退款权限，删掉 role_perm 里的 (101, order:refund)。

<a id="scope"></a>
## 商家和门店

同一个账号可以在多家商家任职。先用账号和当前商家找到成员，再把角色授给这个成员。原来的 user_role 扩展为 grant_scope，每行多一个数据范围。

![账号、商家成员、角色、权限和门店范围的关系](images/ER.png)

图中的 T 代表 tenant_id。沿用上面的例子，张三在商家 1001 的成员编号为 10086。

| tenant_id | member_id | role_id | scope_id | 生效范围 |
| --- | --- | --- | --- | --- |
| 1001 | 10086 | 103 | 1 | ALL，商家 1001 的全部门店 |
| 1001 | 10086 | 101 | 2 | STORE，上海门店 |

- member 对 (T, user_id) 加唯一约束。同一人在不同商家的任职状态相互独立。
- grant_scope 用带 T 的复合外键分别关联成员、角色和范围，防止把另一家商户的角色或门店授给张三。
- scope 取 ALL 时 store_id 必须为空，取 STORE 时必须引用本商家的门店。管理多家门店就写多条授权。

<a id="api"></a>
## 查订单

登录后，服务端从会话取得账号，校验当前商家的成员身份。前端用 GET /me/menus 和 GET /me/permissions 控制菜单和按钮。用户打开订单时，服务端按订单记录里的门店重新鉴权。

![GET /orders/{id} 查询订单详情](images/read.png)

列表查询用 EXISTS 判断是否至少有一条有效授权。上海订单同时命中客服和店长，也只返回一行。分页、统计和导出共用这段过滤条件。

<details>
<summary>展开订单列表 SQL</summary>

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

</details>

未登录返回 401。查不到或无权查看的订单统一返回 404。能看订单但无权退款，返回 403。

## 授权和撤权

管理员通过 GET /members/10086/grants 读取授权集合和版本号。假设当前版本为 25，撤销上海店长时只提交要保留的客服授权。

~~~http
PUT /members/10086/grants
Idempotency-Key: revoke-manager-10086-001
Content-Type: application/json

{
  "expectedRev": 25,
  "grants": [{"roleId": 103, "scopeId": 1}]
}
~~~

这个接口全量替换授权。空数组表示全部回收，缺少 grants 字段则拒绝请求。

![管理员替换成员授权的事务顺序](images/grant.png)

事务内锁定商家的 tenant 行，检查操作人能否授予这些角色和范围，并保证至少保留一名有效管理员。随后按以下顺序处理。

1. **查重。** auth_request 对商家、操作人和幂等键加联合唯一约束。同键同请求返回原结果，同键不同内容返回 409。
2. **比对版本。** 若另一位管理员已提交版本 26，本次修改返回 409，避免覆盖对方的变更。先查重再比版本，才能识别上次已成功但响应丢失的请求。
3. **提交变更。** 增删授权，递增 authz_rev，把变更前后记录、幂等结果和待发事件分别写入 auth_audit、auth_request 和 permission_event，一起提交。

修改整个角色用 PUT /roles/{id}/permissions，员工离职用 POST /members/{id}/disable。两者沿用同一套版本和审计规则。离职还要撤销该商家的会话。

<a id="cache"></a>
## 权限缓存

普通页面可以按成员缓存计算结果。张三卸任前的快照如下，101 是上海门店的编号。

~~~json
{
  "order:read": {"all": true},
  "order:refund": {"storeIds": [101]}
}
~~~

把商家、成员和版本放进缓存键，例如 auth:1001:10086:v25。一次查询读到版本 25 的旧权限，即使在撤权后才写回 Redis，也只能写入 v25。版本和权限必须来自同一份数据库快照。

**仍在读 v25 的服务，依然会放行旧权限。** 菜单可以短暂滞后，退款要在受理事务里查最新授权。

| 生产问题 | 处理方式 |
| --- | --- |
| 数据库提交后，服务在通知缓存前宕机 | 后台重试投递事务中保存的事件。各实例按版本更新，忽略迟到的旧版本 |
| 临时店长 10:05 到期，10:00 刚加载缓存 | 各级缓存最晚在 10:05 失效。新授权即将生效时也按最近的变化时间截断 |
| 一万名客服共用一个角色 | 将成员的角色与范围配对、角色权限分别缓存，各自维护版本。撤销角色能力只更新共享角色版本 |
| 热门角色失效，大量请求同时回源 | 合并同一键的并发加载，限制数据库回源量，观察鉴权 P99 和主库负载 |

商家统一版本实现简单，但一次变更会让整家商户的快照失效。拆分缓存后，如果还保留成员最终快照，读取时必须核对它依赖的角色和范围版本。

<a id="race"></a>
## 退款和撤权同时发生

以退款单提交成功为受理时间。撤权生效后，张三不能再用旧权限创建退款单。已经受理的退款继续处理。

![退款受理与撤权的并发时序](images/refund.png)

假设权限和订单在同一个 PostgreSQL 数据库，隔离级别为 READ COMMITTED。两个事务先锁同一条商家记录，再执行后续查询。

~~~sql
-- 退款事务先取共享锁
SELECT authz_rev FROM tenant WHERE tenant_id = :tenant_id FOR SHARE;

-- 撤权事务先取排他锁
SELECT authz_rev FROM tenant WHERE tenant_id = :tenant_id FOR UPDATE;
~~~

- **退款先拿锁**，服务锁定订单，核对实时授权、实际门店和可退金额。预占金额、创建退款单、写入待发事件一起提交，撤权才能继续。
- **撤权先拿锁**，退款等待撤权提交后再查权限。张三只剩客服角色，退款返回 403。

退款接口返回 202 和退款单号。后台用退款单号幂等调用支付渠道，超时先查原单。确认成功后把预占金额转为已退，确认失败后释放预占。

这个顺序只覆盖遵守同一锁协议的操作。权限和订单拆库后，远程鉴权与落单之间仍可能发生撤权。若要求严格顺序，可以让同一服务串行登记撤权和退款受理决定，订单服务按受理单号幂等执行。

<a id="tests"></a>
## 回归用例

| 场景 | 预期 |
| --- | --- |
| 张三查北京订单，再申请退款 | 详情可见，退款被拒绝 |
| 两个角色都能查上海订单 | 列表只出现一次，金额只统计一次 |
| 撤销店长，但另一个有效角色仍能给上海退款 | 仍允许退款 |
| 用另一商家的门店给张三授权 | 写入失败 |
| 两名管理员同时修改版本 25 | 一个成功，另一个收到 409 |
| 授权成功后响应丢失，原请求重试 | 返回原结果，版本只增加一次 |
| 临时授权到期，旧页面仍显示退款按钮 | 服务端拒绝新退款 |

[返回总目录](../README.md)
