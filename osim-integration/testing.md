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

### 2.2 测试客户端登记（建议）

| 客户端 | 平台类型 | 回调地址（占位符） | Client Secret |
| --- | --- | --- | --- |
| O-SIM 网页端测试 | confidential（BFF） | `https://<OSIM_TEST_WEB_ORIGIN>/auth/sztu/callback` | `<TEST_WEB_CLIENT_SECRET>` 安全渠道交接 |
| O-SIM Windows 端测试 | confidential（服务端代收）或 public + PKCE | `https://<OSIM_TEST_API_ORIGIN>/auth/sztu/windows/callback` 或 `http://127.0.0.1:<PORT>/callback` | 前者为 `<TEST_WINDOWS_CLIENT_SECRET>`；后者无密钥 |
| O-SIM Android 端测试 | confidential（服务端代收）或 public + PKCE | `https://<OSIM_TEST_API_ORIGIN>/auth/sztu/android/callback` 或测试 App Link | 前者为 `<TEST_ANDROID_CLIENT_SECRET>`；后者无密钥 |
| O-SIM 服务端状态查询/内省 | confidential + client_credentials | 无浏览器回调 | `<TEST_SERVER_CLIENT_SECRET>` |

- Client ID 示例（虚构）：`osim-web-test`、`osim-windows-test`、`osim-android-test`、`osim-server-test`；实际值在 Phase 2 登记后通过安全渠道/配置表交付。
- 授权 scope：`openid osim:identity offline_access`；可选 `profile`；`osim:real_name` 单独审批和同意。

### 2.3 虚构测试用户

所有学号/账号/姓名/`sub` 均为虚构测试专用，不得与真实队员对应；密码在种子脚本中随机生成或通过环境安全注入，并另行交接。`sub` 使用固定假值仅用于测试环境可重复断言（生产 `sub` 为随机 `users.id`）。

| 编号 | 角色/场景 | 登录标识（虚构） | 账号状态 | 成员/身份状态 | `sub`（测试假值） | 关键断言 |
| --- | --- | --- | --- | --- | --- | --- |
| T1 | 正常且已完成正式实名认证的队员（测试夹具标记） | 学号 `209900000001` | `enabled` | `member`，`active` | `00000000000000000000000000000001` | 可登录；`real_name_verified=true`；返回 membership |
| T2 | 尚未完成实名认证的队员（仅队伍审核） | 学号 `209900000002` | `enabled` | `member`，`active` | `00000000000000000000000000000002` | 可登录；`real_name_verified=false`；`verification_type=team_review`（`osim:real_name` 才返回） |
| T3 | 教练职位“队长” | 登录账号 `osim_test_captain` | `enabled` | `team_captain`，`active` | `00000000000000000000000000000003` | `member_role=team_captain`；不因教练身份获得 O-SIM 管理员 |
| T3b | 教练/赛训组（可选） | `osim_test_coach` / `osim_test_staff` | `enabled` | `coach` / `training_staff` | `...0004` | 角色映射正确 |
| T4 | 已退队/毕业（非在役） | 学号 `209900000004` | `enabled` | `member`，`inactive`，`ended_on=2026-06-28` | `00000000000000000000000000000005` | 可认证以关联旧账号；`team_access_allowed=false`；校队权限取消，游戏存档保留 |
| T5 | 账号被停用 | 学号 `209900000005` | `disabled` | 学生 `inactive/无效`（原状态保存） | `00000000000000000000000000000006` | 新登录/授权/刷新/刷新 Token 均失败；旧 Token 内省 `active=false`；存档保留 |
| T6 | 尚未绑定 O-SIM 的新用户 | 学号 `209900000006` | `enabled` | `member`，`active` | `00000000000000000000000000000007` | 首次登录可创建唯一关联游戏账号；重复登录不重复创建 |
| T7 | 试训队员（可选） | 学号 `209900000007` | `enabled` | `member`，`trial` | `00000000000000000000000000000008` | `member_status=trial`；权益由游戏策略验证 |
| T8 | 待审核/被拒（可选） | 学号 `209900000008/0009` | `pending`/`rejected` | — | `...0009`/`...000a` | 授权页拒绝认证，不发放授权码 |
| T9 | 管理员（权限隔离） | 登录账号 `osim_test_admin` | `enabled` | `administrator` | 不应获得 Token | 默认拒绝登录 O-SIM；不作为 O-SIM 管理员 |

> T1 的“正式实名认证”仅作为第二阶段新增 `identity_verifications` 的测试夹具；当前系统没有正式实名认证功能，当前真实用户一律 `real_name_verified=false`。

## 3. O-SIM 侧开发联调步骤

1. **确认配置信息**：双方交换 `issuer`、discovery URL、测试 Client ID（Secret 经安全渠道）、回调白名单、scope；O-SIM 提供各环境回调地址、Android 包名/签名指纹、Windows 回调方案。
2. **读取 discovery**：O-SIM 后端请求 `GET /.well-known/openid-configuration`，核对 `issuer` 与配置一致，读取各端点和 `code_challenge_methods_supported`。
3. **准备测试用户**：平台在隔离测试库创建 T1–T6 等虚构账号；O-SIM 使用安全交接的测试密码，不写入仓库。
4. **实现授权发起**：生成 `state`、`nonce`、PKCE `code_verifier`/`S256 challenge`；确认回调地址与登记完全一致。
5. **完成回调处理**：O-SIM 服务端校验 `state` 一次性与过期；用 `code` + `code_verifier` + 客户端认证调用 Token 端点；校验 ID Token（发现/ JWKS/`iss`/`aud`/`exp`/`nonce`）。
6. **获取资料与关联账号**：调用 UserInfo 获取 `sub` 与 `memberships`；按 `(issuer, sub)` 查询或创建游戏账号；记录映射，更新 `profile_revision`。
7. **建立游戏会话**：O-SIM 自己签发会话（网页 Cookie/桌面移动本地安全存储）；平台 Token 只保存在 O-SIM 服务端。
8. **实现刷新与状态校验**：按 Access Token 剩余有效期刷新，保存轮换后的新 Refresh Token；关键操作前调用状态接口或内省。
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

- Discovery/JWKS 缓存与密钥轮换：未知 `kid` 能刷新 JWKS；旧密钥过渡期正常工作。
- Refresh Token 轮换：每次刷新返回新值；旧值重放触发整个 Grant 撤销与告警。
- 限流：超过阈值返回 429 + `Retry-After`，停止重试后恢复。
- 桌面端深链：一次性票据 60 秒过期、二次使用失败；回调不携带平台 Token。
- Android App Links：正确包名/签名指纹可唤起；错误签名无法被验证；不依赖未验证 scheme。
- 错误提示不泄露账号是否存在（登录失败统一提示）；停用/待审核/被拒提示符合中文产品要求。

## 6. 测试结果记录模板（第二阶段使用）

- 测试环境：`<OSIM_TEST_PLATFORM_ORIGIN>` / O-SIM 测试环境
- 执行日期与人员：
- 客户端版本：Web / Windows / Android
- 测试用户编号（不使用真实姓名/密码）：
- 用例编号、请求事件 ID、结果（通过/失败）、缺陷编号：
- 已知限制与待确认项：
