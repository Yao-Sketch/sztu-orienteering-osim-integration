# 测试环境接入与联合验收

## 1. 环境原则

- **禁止使用真实队员账号和密码联调**；禁止把生产库复制到测试环境作为测试数据。
- 测试环境与现有 `data/`、`data-manual/` 分离：使用独立数据目录（如 Phase 2 约定的 `APP_DATA_DIR=<OSIM_TEST_DATA_DIR>`）、独立端口/域名、独立 SQLite 文件、独立 OIDC 签名密钥与 Client Secret。
- 所有测试用户为虚构种子数据；测试密码、Client Secret 只通过安全渠道交接，不写入本仓库、普通文档或聊天消息。
- 测试环境公网地址、端口、域名均为占位符：`<OSIM_TEST_PLATFORM_ORIGIN>`（例如本地联调可用 `http://127.0.0.1:<PORT>`；公网测试必须 HTTPS）。

## 2. 测试环境规划（第二阶段准备）

### 2.1 隔离实例

| 项 | 建议值/做法 |
| --- | --- |
| 服务地址 | `<OSIM_TEST_PLATFORM_ORIGIN>`（待部署确认） |
| 数据目录 | 独立目录，如 `data-osim-test/app.sqlite`（不提交 Git，生产环境不共享磁盘） |
| 附件目录 | `data-osim-test/uploads` |
| 管理员/教练/测试学生 | 由专用初始化脚本在隔离库创建，仅含虚构数据 |
| OIDC 密钥 | 测试专用密钥文件，与生产不同 |
| 启动方式 | 本地 `HOST=127.0.0.1 PORT=<TEST_PORT> APP_DATA_DIR=<OSIM_TEST_DATA_DIR> ... npm start`；公网测试用独立 Docker 实例/独立 Render 服务与持久化磁盘 |
| Cookie | 本地 HTTP 联调可 `COOKIE_SECURE=false`；HTTPS 测试必须 `COOKIE_SECURE=true` |
| 回调地址 | 使用测试环境专用回调，如 `https://<OSIM_TEST_WEB_ORIGIN>/auth/sztu/callback`、`https://<OSIM_TEST_API_ORIGIN>/auth/sztu/windows/callback`、`https://<OSIM_TEST_API_ORIGIN>/auth/sztu/android/callback` |

> 当前仓库尚无正式测试部署与 OIDC 表结构；上述内容需在第二阶段落地并记录实际路径、配置与启动命令。

### 2.2 测试客户端登记（每环境 4 个：3 登录 + 1 状态查询）

每个环境独立登记以下 4 个客户端；`W{环境}` 为 O-SIM 网页 Origin，`G{环境}` 为 O-SIM 游戏后端 API 源，完整 HTTPS URI 待 O-SIM 确认后精确登记：

| 客户端 | 平台类型 | 回调 / 注销返回（拟议） | Client Secret | 允许调用 |
| --- | --- | --- | --- | --- |
| O-SIM 网页端测试 | confidential（网页同源后端） | 回调 `W测试/auth/sztu/callback`；注销返回 `W测试/auth/sztu/signed-out` | `<TEST_WEB_CLIENT_SECRET>` 安全渠道交接 | 换码、刷新自己的授权、UserInfo、**内省本客户端授权**、撤销本客户端 Token、结束会话 |
| O-SIM Windows 端测试 | confidential（游戏后端代收） | 回调 `G测试/auth/sztu/windows/callback`；需要退出平台会话时 `G测试/auth/sztu/windows/signed-out` | `<TEST_WINDOWS_CLIENT_SECRET>` | 同上，由游戏后端调用；设备 `osim://` 深链不登记为平台回调 |
| O-SIM Android 端测试 | confidential（游戏后端代收） | 回调 `G测试/auth/sztu/android/callback`；需要退出平台会话时 `G测试/auth/sztu/android/signed-out` | `<TEST_ANDROID_CLIENT_SECRET>` | 同上，由游戏后端调用；App Link 不登记为平台回调 |
| O-SIM 状态查询服务端测试 | confidential，仅 `client_credentials` | **无浏览器回调、无注销返回地址** | `<TEST_SERVER_CLIENT_SECRET>` | 仅 `POST /oauth/token`（`client_credentials`，scope `osim.accounts.read`）与 `GET /api/osim/v1/accounts/{sub}/status`；**不得调用 UserInfo/内省/撤销用户 Token** |

- Client ID 示例（虚构）：`osim-web-test`、`osim-windows-test`、`osim-android-test`、`osim-server-test`；实际值在 Phase 2 登记后交付，测试/正式环境不共用 Client ID/Secret。
- 三端登录客户端授权 scope：`openid osim:identity offline_access`；首期不申请 `profile`、`osim:real_name`。
- 三端统一由 **O-SIM 后端**创建/保存 `state`、`nonce`、PKCE `code_verifier`，系统浏览器完成平台授权，O-SIM 后端 HTTPS 回调换码；设备只收 60 秒一次性游戏票据（`osim://auth/complete` 或 App Links `W/app/auth/complete`）；平台不登记设备深链。
- **内省归属**：Windows 端只能由其自身 Client ID 内省并撤销自己的授权，网页/Android 同理；状态查询客户端不内省。跨客户端内省不开放。
- 测试表把“状态查询”和“用户 Token 内省”分开登记、分开验收。

### 2.3 虚构测试用户

所有学号/账号/姓名/`sub` 均为虚构测试专用，不得与真实队员对应；密码在种子脚本中随机生成或通过环境安全注入，并另行交接。`sub` 使用固定假值仅用于测试环境可重复断言（生产 `sub` 为随机 `users.id`）。

| 编号 | 角色/场景 | 登录标识（虚构） | 账号状态 | 成员/身份状态 | `sub`（测试假值） | 关键断言 |
| --- | --- | --- | --- | --- | --- | --- |
| T1 | 正常且已完成正式实名认证的队员（测试夹具标记） | 学号 `209900000001` | `enabled` | `member`，`active` | `00000000000000000000000000000001` | 可登录；`real_name_verified=true`；返回 membership |
| T2 | 尚未完成实名认证的队员（仅队伍审核） | 学号 `209900000002` | `enabled` | `member`，`active` | `00000000000000000000000000000002` | 可登录；`real_name_verified=false`；`verification_type=team_review`（`osim:real_name` 才返回） |
| T3 | 教练职位“队长” | 登录账号 `osim_test_captain` | `enabled` | `team_captain`，`active` | `00000000000000000000000000000003` | `member_role=team_captain`；不因教练身份获得 O-SIM 管理员 |
| T3b-1 | 教练职位“教练” | `osim_test_coach` | `enabled` | `coach`，`active` | `00000000000000000000000000000004` | 角色映射正确 |
| T3b-2 | 教练职位“赛训组” | `osim_test_staff` | `enabled` | `training_staff`，`active` | `0000000000000000000000000000000b` | 角色映射正确，不获取管理后台权限 |
| T4 | 已退队/毕业（非在役） | 学号 `209900000004` | `enabled` | `member`，`inactive`，`ended_on=2026-06-28` | `00000000000000000000000000000005` | 可认证以关联旧账号；`team_access_allowed=false`；校队权限取消，游戏存档保留 |
| T5 | 账号被停用 | 学号 `209900000005` | `disabled` | 学生 `inactive/无效`（原状态保存） | `00000000000000000000000000000006` | 新登录/授权/刷新/刷新 Token 均失败；原登录客户端内省 `active=false`；存档保留 |
| T6 | 尚未绑定 O-SIM 的新用户 | 学号 `209900000006` | `enabled` | `member`，`active` | `00000000000000000000000000000007` | 首次登录可创建唯一关联游戏账号；重复登录不重复创建 |
| T7 | 试训队员（可选） | 学号 `209900000007` | `enabled` | `member`，`trial` | `00000000000000000000000000000008` | `member_status=trial`；仅受邀参加指定队内训练，无正式队员资格，不能报名正式赛事 |
| T8-1 | 待审核（可选） | 学号 `209900000008` | `pending` | — | `00000000000000000000000000000009` | 即使数据库成员状态暂为 active 也拒绝认证，不发放授权码 |
| T8-2 | 被拒（可选） | 学号 `209900000009` | `rejected` | — | `0000000000000000000000000000000a` | 拒绝认证，不发放授权码 |
| T9 | 管理员（权限隔离） | 登录账号 `osim_test_admin` | `enabled` | `administrator` | 不应获得 Token | 默认拒绝登录 O-SIM，返回 `access_denied`；不作为 O-SIM 管理员 |

> T1 的“正式实名认证”仅作为第二阶段新增 `identity_verifications` 的测试夹具；当前系统没有正式实名认证功能，当前真实用户一律 `real_name_verified=false`。

## 3. O-SIM 侧开发联调步骤

1. **确认配置信息**：双方交换 `issuer`、discovery URL、测试 Client ID（Secret 经安全渠道）、回调白名单、scope；O-SIM 提供各环境回调地址、Android 包名/签名指纹、Windows 回调方案。
2. **读取 discovery**：O-SIM 后端请求 `GET /.well-known/openid-configuration`，核对 `issuer` 与配置一致，读取各端点和 `code_challenge_methods_supported`。
3. **准备测试用户**：平台在隔离测试库创建 T1–T6 等虚构账号；O-SIM 使用安全交接的测试密码，不写入仓库。
4. **实现授权发起**：**O-SIM 后端**生成并保存 `state`、`nonce`、PKCE `code_verifier`/`S256 challenge`，以及环境、client_id、回调和设备领取凭证摘要；确认回调地址与登记完全一致（设备深链不登记）。
5. **完成回调处理**：O-SIM 服务端校验 `state` 一次性与过期；用 `code` + `code_verifier` + 客户端认证调用 Token 端点；校验 ID Token（发现/ JWKS/`iss`/`aud`/`exp`/`nonce`）。
6. **获取资料与关联账号**：调用 UserInfo 获取 `sub` 与 `memberships`；按 `(issuer, sub)` 查询或创建游戏账号；记录映射，更新 `profile_revision`。
7. **建立游戏会话**：O-SIM 自己签发会话（网页 Cookie/桌面移动本地安全存储）；平台 Token 只保存在 O-SIM 服务端。
8. **实现刷新与状态校验**：按 Access Token 剩余有效期（≤2 分钟前）刷新，保存轮换后的新 Refresh Token；活跃会话每 5 分钟内复核校队权益，关键操作前由**原登录客户端**内省授权，并由**状态查询服务客户端**调用状态接口；资料更新读取 UserInfo，比较 `profile_revision`。
9. **实现错误与降级**：对照 `error-codes.md` 处理 `invalid_grant`/`invalid_token`/`access_denied`/429/5xx；平台不可用时保留离线单机能力，不清存档。
10. **实现注销/撤销入口**：O-SIM 注销游戏会话并撤销自己的 Refresh Token；平台侧“已授权应用”可撤销 O-SIM 授权。
11. **联调回归**：按第 5 节验收用例执行并记录双方环境、时间、请求事件 ID（不记录 Token/密码）。

## 4. 本地接口调试示例（虚构占位符）

> 以下命令仅示意参数格式，`<...>` 全部替换为测试环境实际值；不要把真实凭据粘贴到共享终端日志/文档。

发现：

```bash
curl -sS "https://<OSIM_TEST_PLATFORM_ORIGIN>/.well-known/openid-configuration"
```

Token 交换（服务端，Basic 认证）：

```bash
curl -sS -X POST "https://<OSIM_TEST_PLATFORM_ORIGIN>/oauth/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -u "<CLIENT_ID>:<CLIENT_SECRET_FROM_VAULT>" \
  --data-urlencode "grant_type=authorization_code" \
  --data-urlencode "code=<AUTHORIZATION_CODE>" \
  --data-urlencode "redirect_uri=https://<OSIM_TEST_WEB_ORIGIN>/auth/sztu/callback" \
  --data-urlencode "code_verifier=<PKCE_CODE_VERIFIER>"
```

UserInfo：

```bash
curl -sS "https://<OSIM_TEST_PLATFORM_ORIGIN>/oauth/userinfo" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

状态查询（服务端凭证）：

```bash
curl -sS "https://<OSIM_TEST_PLATFORM_ORIGIN>/api/osim/v1/accounts/<SUBJECT>/status" \
  -H "Authorization: Bearer <SERVICE_ACCESS_TOKEN>"
```

## 5. 联合验收用例（对应任务书 14 项）

| # | 验收项 | 前置/步骤 | 期望结果 |
| --- | --- | --- | --- |
| 1 | 现有校队账号登录游戏 | T1 在网页/Windows/Android 任一客户端完成授权码 + PKCE 流程，使用现有平台账号密码 | 授权成功，O-SIM 获得 Token 与 UserInfo，建立游戏会话；不要求游戏重复注册 |
| 2 | 首次登录创建关联游戏账号 | 用 T6（未绑定）登录 | O-SIM 按 `(issuer, sub)` 创建唯一游戏账号并记录映射 |
| 3 | 重复登录不创建重复用户 | T6 退出后再次登录同一客户端及另一客户端 | 仍映射到同一游戏账号，无重复用户 |
| 4 | 已有游戏账号绑定 | 先以 O-SIM 独立账号/新账号进入，再经明确绑定操作关联 T1；双方身份验证一致；再测试冲突绑定 | 绑定成功且唯一；冲突时拒绝自动合并并提示，不覆盖他人存档 |
| 5 | 多端进入同一游戏账号 | T1 分别从网页端、Windows、Android 登录 | 三端 `sub` 相同、进入同一游戏账号；平台 Token/Client Secret 不出现在客户端 |
| 6 | 修改密码后旧密码失效 | T1 在平台修改密码（或管理员重置）；尝试用旧密码重新授权；用旧 Refresh Token 刷新 | 旧密码新认证失败；旧 Refresh 失败需重新授权；新密码授权成功；游戏存档保留 |
| 7 | 实名认证状态读取与更新 | 读取 T1/T2 `real_name_verified`；测试环境将 T2 标记完成/撤销正式认证并刷新 | 返回状态与更新时间/版本正确变化；`team_review` 不显示为正式实名；敏感 scope 未授权时不返回真实姓名 |
| 8 | 退队后校队权限取消 | 将 T4 或 T1 成员状态改为 `inactive`，刷新/调用状态接口并进入校队专属功能 | 刷新后 `member_status=inactive`、`team_access_allowed=false`，校队专属功能被拒绝；O-SIM 存档/成绩仍在 |
| 9 | 禁用账号认证与会话失效 | 管理员停用 T5 或 T1；尝试新授权、刷新、内省、UserInfo、游戏内关键操作 | 新认证失败；Refresh/内省/UserInfo 失效；游戏校队权益在约定时间内取消；存档保留；未出现数据泄露 |
| 10 | 取消授权后无法获取受保护资料 | 用户在平台撤销 O-SIM 授权；O-SIM 再请求 UserInfo/刷新/内省 | 返回 `invalid_token`/`invalid_grant` 或 `active=false`，不能获取资料；O-SIM 引导重新授权 |
| 11 | 平台不可用不影响离线单机 | 停止/断开测试平台服务；启动 O-SIM 离线模式/进行单机游戏；恢复平台 | 离线单机可正常游玩；已缓存游戏数据不丢失；恢复后重新校验 Token/刷新 |
| 12 | 不同队员无串号/越权 | T1 与 T2 分别登录，使用彼此 `sub`/Token/游戏会话访问资源；尝试用 T1 Token 查 T2 状态 | 数据隔离；不能越权读取或修改；状态接口只按授权服务凭证查询且不返回他人隐私 |
| 13 | 重复回调、过期授权码、无效 Token | 重放同一授权码；使用过期授权码；使用伪造/过期/错误签名 Token 调用 UserInfo/状态查询 | 均被拒绝（`invalid_grant`/`invalid_token` 等）；重复授权码触发安全审计；不产生额外 Token 或数据 |
| 14 | 全流程安全边界 | 检查客户端/日志/仓库/配置：无 Client Secret/私钥/密码/Token；回调精确匹配；无通配符；管理端日志与 O-SIM 权限隔离 | 符合 `security.md` 红线；管理员账号不能自动成为 O-SIM 管理员；敏感 scope 需明确同意 |

### 5.1 额外技术验收（建议）

- Discovery/JWKS 缓存与密钥轮换：Discovery/JWKS 可公开缓存；未知 `kid` 能限频刷新；旧密钥过渡期正常工作；伪造/错误算法 Tokens 被拒绝。
- Refresh Token 轮换与并发：每次刷新返回新值；旧值重放触发整个 Grant 撤销与告警；同一授权并发刷新/重复换码有确定结果且不产生额外 Token。
- 分客户端撤销隔离：仅撤销 Windows 授权后，Windows 内省 `active=false`、网页端仍可正常使用；不出现跨客户端内省提权。
- 服务客户端边界：状态查询服务客户端只能调用状态接口；尝试调用 UserInfo/内省/撤销返回 403/`invalid_client`/拒绝。
- 状态与授权分离：修改密码/重置/取消授权后，即使状态接口 `account_status=enabled`，原登录客户端内省也必须 `active=false`。
- 版本与混乱数据：资料/成员/角色变更导致 `profile_revision` 递增；乱序事件/旧版本不覆盖新状态；重复或冲突 membership 暂停该队权益并重新查询。
- 限流：超过阈值返回 429 + `Retry-After`，停止重试后恢复；共享校园出口 NAT 场景不因低阈值 IP 被误封；Token 端点 100 人/分钟同客户端登录压测满足预期。
- 桌面端/Android 票据：一次性票据 60 秒过期、二次使用失败、错设备领取失败；回调/深链不携带平台 Token 或授权码；系统浏览器跨站回跳正常（含 Strict Cookie 兼容方案）。
- Windows 回调只登记 O-SIM 后端 HTTPS 地址；Android `assetlinks.json` 正确包名/签名指纹可唤起，错误签名不被验证为 App Link；不依赖未验证 scheme。
- 错误提示不泄露账号是否存在（登录失败统一提示）；停用/待审核/被拒/管理员拒绝提示符合中文产品要求；`access_denied` 不单独使用 `ADMIN_NOT_ALLOWED`。
- 教练物理删除后状态/授权查询返回 404 `ACCOUNT_NOT_FOUND`；`sub` 永不复用；退队/毕业保留 O-SIM 存档与独立登录能力；平台离线时单机可玩且恢复后重新校验。

## 6. 测试结果记录模板（第二阶段使用）

- 测试环境：`<OSIM_TEST_PLATFORM_ORIGIN>` / O-SIM 测试环境
- 执行日期与人员：
- 客户端版本：Web / Windows / Android
- 测试用户编号（不使用真实姓名/密码）：
- 用例编号、请求事件 ID、结果（通过/失败）、缺陷编号：
- 已知限制与待确认项：
