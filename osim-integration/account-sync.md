# 账号与身份变更同步机制

## 1. 设计原则

1. **Token 短期有效**：Access Token 15 分钟；每次刷新都重新读取最新的账号状态、授权范围和用户资料。
2. **关键动作重新校验**：授予/变更校队身份权益、解绑/绑定校队账号、进入需要队伍身份的功能前，O-SIM 先由原签发登录客户端内省确认该授权 `active=true`，再由状态查询服务客户端调用账号状态接口确认资格（或强制刷新后重新读取 UserInfo）。
3. **权限变化与游戏资产分离**：
   - 校队身份失效/退队/毕业：取消校队身份和相关权限，**不删除 O-SIM 存档、历史成绩、个人资产**。
   - 校队账号认证失效（停用/改密后未重新认证/撤销授权）：后续认证失败，已有游戏会话应在约定时间内降级或失效；不得删除游戏存档。
   - O-SIM 独立游戏账号失效（O-SIM 自己封禁/注销）：由 O-SIM 自行管理，不影响校队账号；反之亦然。
4. **不能把管理员身份映射为 O-SIM 管理员**：校队管理员不默认允许登录 O-SIM；O-SIM 管理员权限只由 O-SIM 自己管理。
5. **Webhook 不替代登录/刷新校验**：Webhook 只做加速通知，最终以用户刷新/UserInfo/内省/状态接口的结果为准。

## 2. 现有平台可触发点与第二阶段改造

| 变更 | 现有代码入口 | 现有行为 | 第二阶段需补充 |
| --- | --- | --- | --- |
| 修改密码 | `auth.changePassword`（`POST /api/auth/change-password`） | 校验当前密码，scrypt 重哈希，删除该用户全部 Session，写审计 | 更新 `profile_revision`/`profile_updated_at`；撤销该用户全部 OIDC Grant/Refresh Token；使旧密码立即失效 |
| 管理员重置学生密码 | `accounts.resetStudentPassword` | 重哈希新密码，删除该学生全部 Session，写审计 | 同上；O-SIM 后续刷新/重新认证失败 |
| 学生注册/审核 | `auth.registerStudent`、`members.reviewRegistration` | 新账号 pending；通过后 enabled + 成员状态；拒绝 rejected + invalid；写审计和通知 | 审核通过/拒绝写入版本与状态；OIDC 状态查询反映；拒绝注册不发放 Token |
| 教练账号创建/编辑/停用 | `accounts.createCoachAccount`、`updateCoachAccount`、`updateAccountStatus` | 创建登录账号；编辑登录账号/姓名/联系方式/职位；启停并清 Session | 更新版本；账号停用时撤销 OIDC Grant；修改职位同步 `member_role` |
| 账号停用/启用 | `accounts.updateAccountStatus` | 学生停用时 member_status 置 invalid 并记住原状态；删除全部 Session；重新启用恢复 | 停用：撤销全部 OIDC Grant/Refresh；启用：不恢复旧 Token，仅允许重新登录授权 |
| 修改成员状态 | `members.setMemberStatus` | active/inactive/trial 切换；写 member_status_history、审计；可能触发积分重算/考勤作废 | 更新版本与 membership `member_status`；inactive 后不再返回可用的队伍权益（是否仍允许登录由策略确认）；不自动删除 O-SIM 存档 |
| 教练编辑学生资料 | `members.editMemberProfile` | 可改学号/姓名/性别/联系方式/入队与停止日期；写审计 | 更新版本；姓名变化需使队伍审核状态按规则更新（不能继续声称已验证新姓名） |
| 学生提交/教练审核资料申请 | `members.submitProfileRequest`、`reviewProfileRequest` | 修改姓名/性别/联系方式申请，教练通过/拒绝并写审计 | 通过后更新版本；若姓名变更，重新记录 `team_review` 审核时间/状态 |
| 实名认证完成/撤销 | **当前不存在** | 无 | 新增 `identity_verifications` 及状态变更逻辑，更新版本和 `real_name_verified`/`verification_type`/`verified_at` |
| 用户取消 O-SIM 授权 | **当前不存在** | 无 | 新增“已授权应用”管理页/接口，撤销对应 Grant、Refresh Token 与同意记录，写审计 |
| 平台退出登录 | `removeSession`（`POST /api/auth/logout`） | 仅删除当前 Session | 建议同步撤销该用户全部 OIDC Refresh Token（至少结束 OIDC 会话），具体待确认 |
| 用户加入/退出队伍、毕业 | **当前为单队伍**：加入=审核通过；退出/毕业=成员状态切为 inactive；无独立毕业操作 | 只能通过成员状态表达 | 标记 `inactive` + `ended_on`/`tenure_stop_on`；未来多队伍使用独立成员关系表 |
| 管理员删除教练账号 | `accounts.deleteCoachAccount` | 无业务引用时物理删除用户并清 Session | 撤销其 OIDC Grant，删除后 `sub` 不再有效且不再分配；不得影响其他账号 |
| 用户注销账号 | **当前不支持** | 无 | 预留 `deactivated`；若未来实现需定义保留、匿名化与 O-SIM 通知，不自动删游戏存档 |

## 3. 最大生效延迟（目标值）

| 变更类型 | 用户主动认证时（登录/刷新） | O-SIM 不主动刷新的本地会话/缓存 | 关键操作前重新校验 | 备注 |
| --- | --- | --- | --- | --- |
| 密码修改/重置 | 旧密码立即失败；对应旧登录客户端内省立即 `active=false`；Refresh Token 立即撤销（第二阶段实现联动） | 建议 O-SIM 下次刷新（≤15 分钟）失效；若要求立即踢出，O-SIM 应按活跃会话 5 分钟内复核/内省；不依赖只有状态接口 | 重新认证/刷新失败即要求重新登录 | 旧密码在新认证中立即不可用；状态接口 `account_status` 可能仍为 `enabled`，不能据此判断旧授权有效 |
| 姓名/昵称/头像等资料修改 | 刷新或 UserInfo 立即返回新值，`profile_revision` 递增 | ≤15 分钟；O-SIM 对资料缓存/普通刷新不晚于 15 分钟 | 刷新后取最新 | `updated_at`/`profile_revision` 变化用于增量检测 |
| 正式实名认证完成/撤销 | 刷新/UserInfo 立即反映，`profile_revision` 递增 | ≤15 分钟 | 涉及实名参赛权益前重新校验 | 当前系统无私自实名流程；Phase 2 记录审计 |
| 成员状态变化（在役/试训/非在役/退队/毕业） | 刷新/状态接口/UserInfo 立即反映，`profile_revision` 递增 | ≤15 分钟；O-SIM 活跃在线会话每 5 分钟内复核校队权益，越权风险高的操作实时复核 | 进入队伍专属功能/报名/权益前校验 | 取消校队权益但不删除游戏存档 |
| 角色/职位变化 | 刷新/UserInfo 立即反映，`profile_revision` 递增 | ≤15 分钟 | 权限提升/管理操作前校验 | 例如赛训组→教练 |
| 账号停用 | 登录/刷新/对应登录客户端内省/UserInfo 立即失败；平台 Session 立即删除 | 若 O-SIM 仅本地验 JWT 且不内省，最长 ≤15 分钟（Access Token 剩余有效期）；O-SIM 每 5 分钟复核使延迟≤5 分钟 | 必须重新校验 | 停用不等同删除游戏存档 |
| 取消 O-SIM 授权 | 刷新/该客户端内省/UserInfo 立即失败 | Access Token 若仅本地校验则最长 ≤15 分钟；内省立即失效 | 必须重新校验 | 仅影响对应客户端授权，其他客户端不受影响 |
| 平台普通退出 | 结束当前平台/浏览器会话；不批量撤销其他设备授权 | 当前设备立即；其他设备各自授权保持 | 当前设备重新登录 | 密码修改/重置/停用/取消授权才撤销对应或全部 Grant |
| 登录/新授权 | 立即 | 立即 | — | 首次登录创建/关联游戏账号 |
| 账号恢复启用 | 启用后下一次登录/授权立即可用 | 旧 Token 不恢复，必须重新登录授权 | — | 管理员重新启用 |

> 关键前提：O-SIM 若完全在本地离线验证 Access Token 且从不调用内省/状态接口，则无法在 15 分钟内感知撤销；O-SIM 后端作为资源服务器应优先使用 Webhook（可选）或内省/状态缓存（≤5 分钟），并把校队权限作为可随时收回的授权而非永久属性。

### 3.1 第一阶段同步模式

第一阶段采用：

1. **登录时查询**：授权码换 Token 后立即调用 UserInfo；首次按 `(issuer, sub)` 创建/关联 O-SIM 游戏账号。
2. **定期/刷新校验**：Access Token 过期前刷新；刷新时获取新的 ID/Refresh Token 并调用 UserInfo/状态查询更新资料。
3. **关键操作前重新校验**：
   - 进入需要校队身份的比赛/队伍功能；
   - 修改与校队身份绑定的游戏账号资料；
   - 解绑/重新绑定校队账号；
   - 管理员敏感操作前可用状态查询/内省确认；
   - **先核授权，再核资格**：以原登录客户端内省对应授权 `active=true`，再以服务端凭证查状态接口确认 `account_status=enabled`、`authentication_allowed=true`，涉及校队权益再确认 `team_access_allowed=true` 与目标队伍关系。
4. **本地缓存上限**：O-SIM 对校队身份/队伍角色缓存不超过 5 分钟（活跃在线会话每 5 分钟内复核一次），或每次关键操作重新查询状态 API；不得无限期缓存。
5. **状态与授权分离**：账号状态接口只说明账号是否可用，不能证明某客户端授权仍有效；旧授权在改密、重置、停用、取消授权后必须由原登录客户端内省得到 `active=false`。

### 3.2 资料变更检测

- 第二阶段为 O-SIM 提供稳定的**账号级** `profile_revision`（单调整数）与 `profile_updated_at`（ISO 时间）；UserInfo 与状态接口返回**同一版本**，O-SIM 记录并比较。
- 现有 `users.updated_at` 会被每次登录刷新，**不能直接用来判断资料变化**；在完成改造前不要把 `updated_at` 变化直接视为资料变更。
- 用户资料、成员状态、角色/职位、账号状态、实名状态任一变化时 `profile_revision` 递增；密码修改也撤销授权并至少递增版本；普通登录不递增。
- 无逐成员版本字段：O-SIM 不得按成员数组顺序、登录时间或其他队伍状态消歧。若同一 `(school_id, team_id)` 出现重复/冲突、版本缺失或倒退、成员变化发生在关键操作前，应暂停该队权益并重新获取最新 UserInfo/状态接口；若仍冲突，按异常处理并告警。
- 状态查询接口每次返回轻量状态，O-SIM 可轮询/在打开应用时检查；不得高频轮询（建议每设备最多每分钟 1 次，后台任务按需）；O-SIM 采用活跃会话 5 分钟内复核、关键操作实时复核。

## 4. 三种“失效”的明确区分

| 情况 | 含义 | 平台状态 | O-SIM 应做什么 | 不应做什么 |
| --- | --- | --- | --- | --- |
| 校队成员身份失效 | 用户退队/毕业/非在役 | `account_status=enabled` 且 `member_status=inactive`（或未来 membership 状态 inactive） | 取消校队身份与队伍权限；停止校队专属入口；允许进入游戏自身账号/存档 | 不删除 O-SIM 存档、历史成绩、个人资产；不自动封禁独立游戏账号 |
| 校队账号认证失效 | 账号停用、密码被修改后旧凭据失效、授权被撤销、Token 过期/非法 | `account_status=disabled` 或 Grant 撤销/Refresh 失效 | 结束或降级校队登录态，要求重新登录/重新授权；必要时提示账号不可用 | 不删除游戏存档；不把平台临时故障当成注销 |
| O-SIM 独立游戏账号失效 | O-SIM 自己禁用/注销独立账号 | 平台账号可能仍正常 | 由 O-SIM 按自己的规则拒绝游戏登录，不影响校队平台账号 | 不回写或停用校队平台账号 |

补充：**管理系统暂时不可用**时，O-SIM 已登录的本地会话在允许策略内继续可用，离线单机功能必须可玩；O-SIM 不能因为刷新失败就清空存档或删除账号。恢复连接后若 Token/授权已失效，再要求重新校队登录。

## 5. 密码变更联动

- 用户修改密码（平台或管理员重置）后：
  - 平台删除该用户全部现有 Session；
  - 第二阶段平台撤销该用户全部 OIDC Grant 与 Refresh Token，OIDC 会话失效；
  - 旧密码在后续任何新认证中立即失败（现有 `verifyPassword` 已保证）；
  - 原登录客户端内省旧授权立即返回 `active=false`（即使状态接口的 `account_status` 仍显示 `enabled`）；
  - 新密码仅通过平台自身登录页输入，O-SIM 永远不接触密码；
  - 已签发的 Access Token 若为 JWT，原登录客户端内省会立即返回 `active=false`；若只本地验签，最多 15 分钟自然过期。状态接口 `account_status=enabled` 不代表旧授权仍有效；O-SIM 对敏感操作要求重新认证/实时内省。
- O-SIM 游戏侧自身会话：建议 Refresh 失败或原登录客户端内省 `active=false` 时，要求重新进行校队登录；是否立即结束游戏会话由 O-SIM 产品决定，但不得删除存档。

## 6. 账号注销、删除与数据保留

- 当前学生账号没有删除入口，只有停用/拒绝；教练在无业务引用时可由管理员物理删除。
- 用户注销（`deactivated`）为预留能力，尚未实现；若未来实现：
  - 账号停止认证并撤销所有 OIDC Grant；
  - 平台按法规/校规保留必要历史记录或匿名化；
  - O-SIM 应保留其独立游戏账号、存档和历史成绩的处置策略由 O-SIM 自行制定，双方不得自动删除对方数据；
  - `sub` 永不复用于新账号。
- 退队/毕业只改变成员状态为 `inactive`，不得自动注销校队账号或删除平台历史记录；O-SIM 仅取消校队权益。

## 7. Webhook 身份变更通知（可选，建议后续阶段）

当前平台**没有 Webhook**。若后续启用，建议设计如下：

- 方向：平台 → O-SIM 提供的 HTTPS 接收地址 `<OSIM_WEBHOOK_URL>`。
- 事件类型：
  - `account.disabled`、`account.enabled`
  - `member.status_changed`
  - `profile.updated`
  - `identity_verification.changed`
  - `authorization.revoked`
  - `password.changed`（仅通知撤销认证，不含密码）
- 请求示例：

```json
{
  "id": "evt_01JQZ8FICTIONAL",
  "type": "member.status_changed",
  "version": 1,
  "issuer": "https://<PLATFORM_PUBLIC_ORIGIN>",
  "occurred_at": "2026-12-22T08:00:00Z",
  "data": {
    "sub": "0123456789abcdef0123456789abcdef",
    "profile_revision": 8,
    "member_status": "inactive"
  }
}
```

- 安全：
  - HTTPS 仅 TLS 1.2+；O-SIM 提供接收 URL，平台只向登记的 URL 发送。
  - 每个事件带 `X-OSIM-Event-Id`（唯一 UUID/ULID，用于去重）、`X-OSIM-Timestamp`（Unix 秒）、`X-OSIM-Signature: v1=<hex>`；签名为 `HMAC-SHA256(webhook_secret, timestamp + "." + raw_body)`，共享密钥通过安全渠道交接并存于服务端。
  - O-SIM 校验时间戳在 ±300 秒内防止重放；按 `event_id` 去重（建议保留 24 小时以上）；拒绝签名不符的事件并告警。
- 重试与顺序：
  - 2xx 视为成功；非 2xx/超时（5 秒）按指数退避重试，建议 1 分钟、5 分钟、30 分钟、2 小时、6 小时共 5 次；仍失败进入死信/告警。
  - 事件可能乱序或重复，O-SIM 必须按 `profile_revision`/`occurred_at` 幂等处理，旧版本事件不得覆盖新状态。
  - Webhook 仅作加速；丢事件或不可达时仍由刷新/状态查询兜底。
- 首阶段不启用 Webhook，最大生效延迟按 §3 表格；如 O-SIM 需要更快的停用/退队通知，可作为第二阶段末或第三阶段增强。

## 8. O-SIM 侧落地建议（由 O-SIM 团队实现）

1. 建立 `(issuer, sub)` → 内部游戏账号映射表并加唯一索引。
2. 独立游戏账号（游客/本地账号）与校队关联账号采用不同标记；绑定需明确用户操作、防重复绑定/冲突提示。
3. 每次登录/刷新后更新本地缓存的 `memberships` 与 `profile_revision`，并按 `team_id` 校验权限，不按姓名/学号/手机号合并。
4. 保存 Refresh Token 使用服务端加密，不写日志；Access Token 不落浏览器 localStorage；桌面/移动端只保存游戏会话/一次性票据。
5. 刷新失败/内省失败时按错误类型处理：`invalid_grant`/`invalid_token` 要求重新校队登录；`429`/`5xx` 做退避且保留离线能力，不删除存档。
6. 记录关键事件审计（不含 Token/密码）：绑定、解绑、校队登录、刷新失败、撤销、账号状态变化。
