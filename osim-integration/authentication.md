# 统一身份认证方案（OIDC / OAuth 2.0）

> 本文件描述第一阶段**接口设计草案**。所有 `https://<PLATFORM_PUBLIC_ORIGIN>`、`<CLIENT_ID_*>`、`<...>` 均为待确认占位符，不是已上线地址或真实凭据。

## 1. 方案概览

- 协议：OpenID Connect 1.0（建立在 OAuth 2.0 Authorization Code 之上）。
- 授权流程：**Authorization Code + PKCE S256**，所有客户端（包括服务端 confidential 客户端）都启用 PKCE，拒绝 `plain`。
- 身份提供方：校队管理系统内置/共用的统一身份认证中心（以下简称“平台 IdP”）。
- 接入应用：O-SIM（网页端、Windows 客户端、Android 客户端）。
- Token 交换：推荐由 **O-SIM 游戏后端**统一完成，Client Secret 只保存在 O-SIM 服务端；Windows/Android 使用系统浏览器，客户端不内置需要保密的应用密钥。
- 永久用户标识：`sub = users.id`，全局稳定且永不重复分配；O-SIM 使用 `(issuer, sub)` 关联内部游戏账号。
- O-SIM 自己签发游戏登录会话，不直接使用校队平台 Session Cookie，也不获得平台会话令牌。

### 1.1 为什么不直接复用现有 Session

现有 Session 是平台专用的不透明 Cookie（`sztu_session`），只适用于同源浏览器访问平台 API。O-SIM 是独立应用且包含桌面/移动客户端，必须通过标准授权流程取得授权范围内的身份信息，不能共享 Cookie 或开放平台数据库接口。

### 1.2 推荐组件与备选

- 推荐：成熟 OIDC Provider 库（如 `oidc-provider`）挂载到现有 Node 服务，SQLite adapter 持久化；不自行发明 Token 格式与签名逻辑。
- 备选：若无法引入依赖，实现 OAuth 2.0 Authorization Code + PKCE 最小子集，并保持同一套端点/字段/discovery 契约，标注不一致处，后续可无痛迁移。无论哪种，禁止自行实现密码学原语。

---

## 2. 服务发现与端点

最终路径以 `GET /.well-known/openid-configuration` 返回为准。O-SIM 必须读取 discovery，不得硬编码路径；建议相对路径如下：

| 项目 | 建议路径 | 说明 |
| --- | --- | --- |
| `issuer` | `https://<PLATFORM_PUBLIC_ORIGIN>`（无尾部 `/`） | 必须在正式环境固定，全系统一致 |
| `discovery_url` | `https://<PLATFORM_PUBLIC_ORIGIN>/.well-known/openid-configuration` | 返回所有端点与能力 |
| `authorization_endpoint` | `https://<PLATFORM_PUBLIC_ORIGIN>/oauth/authorize` | 浏览器跳转授权 |
| `token_endpoint` | `https://<PLATFORM_PUBLIC_ORIGIN>/oauth/token` | 服务端换取/刷新 Token |
| `userinfo_endpoint` | `https://<PLATFORM_PUBLIC_ORIGIN>/oauth/userinfo` | Bearer Access Token 获取身份资料 |
| `jwks_uri` | `https://<PLATFORM_PUBLIC_ORIGIN>/oauth/jwks` | 签名公钥集合 |
| `end_session_endpoint` | `https://<PLATFORM_PUBLIC_ORIGIN>/oauth/session/end` | RP 发起注销 |
| `revocation_endpoint` | `https://<PLATFORM_PUBLIC_ORIGIN>/oauth/token/revocation` | 撤销 Token |
| `introspection_endpoint` | `https://<PLATFORM_PUBLIC_ORIGIN>/oauth/token/introspection` | Token 有效性查询 |
| 自定义账号状态 API | `https://<PLATFORM_PUBLIC_ORIGIN>/api/osim/v1/accounts/{sub}/status` | 需客户端凭证，详见 `api-reference.md` |

> 实际路径在第二阶段实现时确定并写入 discovery；若与上表不同，以 discovery 为准。O-SIM 应缓存 discovery（建议 1 小时，遵循 `Cache-Control`）。

### 2.1 Discovery 返回字段（草案示例）

```json
{
  "issuer": "https://<PLATFORM_PUBLIC_ORIGIN>",
  "authorization_endpoint": "https://<PLATFORM_PUBLIC_ORIGIN>/oauth/authorize",
  "token_endpoint": "https://<PLATFORM_PUBLIC_ORIGIN>/oauth/token",
  "userinfo_endpoint": "https://<PLATFORM_PUBLIC_ORIGIN>/oauth/userinfo",
  "jwks_uri": "https://<PLATFORM_PUBLIC_ORIGIN>/oauth/jwks",
  "end_session_endpoint": "https://<PLATFORM_PUBLIC_ORIGIN>/oauth/session/end",
  "revocation_endpoint": "https://<PLATFORM_PUBLIC_ORIGIN>/oauth/token/revocation",
  "introspection_endpoint": "https://<PLATFORM_PUBLIC_ORIGIN>/oauth/token/introspection",
  "response_types_supported": ["code"],
  "response_modes_supported": ["query"],
  "grant_types_supported": ["authorization_code", "refresh_token", "client_credentials"],
  "subject_types_supported": ["public"],
  "id_token_signing_alg_values_supported": ["RS256"],
  "scopes_supported": ["openid", "profile", "osim:identity", "osim:real_name", "offline_access"],
  "osim_service_scopes_supported": ["osim.accounts.read"],
  "claims_supported": [
    "sub", "iss", "aud", "exp", "iat", "auth_time", "nonce",
    "user_id", "account_status", "real_name_verified", "memberships",
    "profile_revision", "nickname", "avatar_url", "updated_at",
    "real_name", "verification_type", "verified_at"
  ],
  "code_challenge_methods_supported": ["S256"],
  "token_endpoint_auth_methods_supported": ["client_secret_basic", "client_secret_post", "none"],
  "introspection_endpoint_auth_methods_supported": ["client_secret_basic", "client_secret_post"],
  "revocation_endpoint_auth_methods_supported": ["client_secret_basic", "client_secret_post"],
  "claims_parameter_supported": false,
  "request_parameter_supported": false,
  "require_pushed_authorization_requests": false,
  "osim_api_version": "v1",
  "osim_api_base": "https://<PLATFORM_PUBLIC_ORIGIN>/api/osim/v1"
}
```

> `scopes_supported` 中 `osim:identity`、`osim:real_name` 为自定义用户 scope；`osim_service_scopes_supported` 仅用于服务端 `client_credentials`（`osim.accounts.read`），**不得向普通用户申请**。OIDC 库可能按 `:` 校验 scope 字符，需要在实现阶段验证 adapter/配置兼容性。

---

## 3. Issuer 与 Subject 定义

### 3.1 issuer

- 值为平台正式公网地址，形如 `https://<PLATFORM_PUBLIC_ORIGIN>`，无尾部斜杠、无查询参数、无片段。
- 所有 ID Token、Access Token（若为 JWT）、内省响应、UserInfo 中若携带 `iss`，必须完全等于 discovery 的 `issuer`。平台会在 UserInfo 中返回 `iss`；O-SIM 必须先以 Discovery 的 `issuer` 精确核对 ID Token 的 `iss`，并核对 UserInfo 的 `iss`（若返回）与 Discovery 精确一致，以及 UserInfo 的 `sub` 与 ID Token/已关联身份一致。
- 正式环境、测试环境使用**不同的 issuer**（不同域名/端口），O-SIM 必须把 issuer 纳为账号关联键的一部分，不能只按 `sub` 关联。
- 迁移部署环境时不得悄悄复用旧 issuer；若必须更换域名，需双方制定迁移窗口及新旧 issuer 映射，不得自动合并账号。

### 3.2 subject

- `sub` 直接使用 `users.id`：16 字节密码学随机数的 32 位小写十六进制字符串。
- 该字段是 `users` 表主键，创建后不修改；修改用户名、学号、姓名、手机号、密码、角色、所属队伍均不会改变 `sub`。
- 学生和教练账号均不复用 `sub`；随机 128 位碰撞概率可忽略；教练账号物理删除后其 `sub` 也不再分配。
- 现有学号 `login_id` **可以被教练修改**（编辑学生资料时修正学号），因此不能作为 subject，也不能作为唯一关联依据。
- `subject_types_supported` 固定为 `public`：同一用户在网页端、Windows 端、Android 端使用同一 issuer 时获得**完全相同的 `sub`**，无需额外 pairwise 映射。
- 如果未来接入外部学校/第三方应用需要 pairwise，应另行设计并保持已有 O-SIM 的 public subject 兼容，不在第一阶段引入。
- O-SIM 必须：
  - 使用 `(issuer, sub)` 唯一关联游戏账号；
  - 不得按姓名、手机号、学号、邮箱自动合并账号；
  - 已有独立游戏账号绑定校队账号时，必须在用户明确操作且双方身份验证后建立绑定，并处理冲突。

### 3.3 用户标识边界

- `sub` / `user_id` 只作为不透明字符串使用，不解析内部含义。
- 学号 `login_id`、联系方式 `contact`、密码哈希、Session Token 不返回给 O-SIM。
- `member_id` 是队伍成员关系标识；单队伍阶段可等于 `users.id`，多队伍阶段应使用独立成员关系 ID。O-SIM 关联游戏账号时必须使用 `sub`，不能使用 `member_id` 或学号。

---

## 4. Scope 与 Claim

### 4.1 Scope 定义

| Scope | 必要性 | 返回字段 | 说明 |
| --- | --- | --- | --- |
| `openid` | 必需 | `sub` | OIDC 必需 |
| `osim:identity` | 建议 O-SIM 必需 | `user_id`（同 `sub`）、`account_status`、`real_name_verified`、`memberships[]`、`profile_revision`、`updated_at` | 账号状态、队伍/角色/在队状态；当前 O-SIM 默认申请 |
| `offline_access` | 需要 Refresh Token 时必需 | 无额外字段 | 发放 Refresh Token |
| `profile` | 可选，首期不申请 | `nickname`、`avatar_url`（当前均为 `null`） | 当前系统无昵称/头像字段 |
| `osim:real_name` | 敏感、默认不申请 | `real_name`、`verification_type`、`verified_at` | 仅实名参赛等必要场景，需用户明确同意 |
| `osim.accounts.read` | 仅服务端客户端凭证 | 无用户 claims | 仅 `client_credentials`；不得向普通用户申请或授权 |

说明：

- 第一阶段 O-SIM 默认请求 scope：`openid osim:identity offline_access`。
- `profile` 可在需要游戏内显示昵称/头像时申请；但当前平台不提供昵称/头像，返回 `null`，O-SIM 应回退使用自己的游戏内昵称/头像。
- `osim:real_name` 必须与 `osim:identity` 分开授权，不得默认勾选；用户拒绝该 scope 时 O-SIM 仍应能完成基础登录。
- 不提供 `contact`、`grade`、`sex`、`student_number`、积分、训练、考勤、健康等 scope。
- `osim:identity`、`osim:real_name` 是拟用名称；若 OIDC 库限制 scope 字符，可改为 `osim_identity`、`osim_real_name`，以 discovery 为准（在第二阶段冻结）。

### 4.2 UserInfo / ID Token Claims

- `iss`：UserInfo 响应返回，必须与 Discovery 的 `issuer` 精确一致。
- `sub`：永久用户标识，必返；O-SIM 必须校验 UserInfo 的 `sub` 与 ID Token/已关联身份一致。
- `user_id`：与 `sub` 相同的兼容别名，必返。
- `account_status`：`enabled`（当前可认证态）；状态查询 API 还可能返回 `disabled`/`pending`/`rejected`/`deactivated`（预留）。持有有效访问令牌时通常为 `enabled`。
- `real_name_verified`：**必返布尔值**，是否完成**正式实名认证**。当前系统没有正式实名认证能力，因此第二阶段初期对真实用户返回 `false`，除非产品确认新增受控实名核验流程；若旧响应缺失该字段，O-SIM 按“未证明/否”处理。
- `profile_revision`：**账号级单调整数**，所有资料/角色/成员/账号/实名状态变化时递增，普通登录不递增；UserInfo（`osim:identity`）与状态接口返回同一版本。无逐成员版本字段。
- `memberships`：数组，每项包含（同一用户每个 `(school_id, team_id)` 最多一条当前记录）：
  - `school_id`、`school_name`（`school_name` 必返字符串）
  - `team_id`、`team_name`
  - `member_id`
  - `member_role`：`member`（学生/队员）、`team_captain`（教练职位“队长”）、`coach`（教练职位“教练”）、`training_staff`（教练职位“赛训组”）
  - `member_status`：`active`（在役/在职）、`inactive`（非在役/退队/毕业）、`trial`（试训）、`invalid`（无效数据；正常认证流程不应返回）
  - `joined_on`：入队日期 `YYYY-MM-DD` 或 `null`
  - `ended_on`：离队/停止计算队龄日期 `YYYY-MM-DD` 或 `null`
  - 若同一 `(school_id, team_id)` 出现重复/冲突记录，O-SIM 不得按数组顺序取“最新”，应暂停该队权益并重新获取 UserInfo/状态；若 `profile_revision` 缺失或倒退，不得据此提权，关键操作前重新查询。
- `updated_at`：用户身份/资料最后变更时间，遵循 OIDC 标准使用 Unix 秒（整数）；与现有 `users.updated_at` 不同，Phase 2 必须使用独立 `profile_updated_at`/`profile_revision`，避免登录刷新导致误判。
- `nickname`、`avatar_url`：当前返回 `null`（仅在授予 `profile` 时可能返回）。
- `real_name`：真实姓名（敏感），仅在授予 `osim:real_name` 时返回；来源为 `users.name`，属于用户填写 + 教练审核，不等同于正式实名认证。未授权时**省略**该字段。
- `verification_type`：`none` | `team_review` | `formal_real_name`（拟新增枚举）；`team_review` 仅表示队伍身份审核，不等同于实名认证。未授权 `osim:real_name` 时省略。
- `verified_at`：对应审核/认证完成时间（ISO 8601 UTC），未知为 `null`。未授权 `osim:real_name` 时省略。

> 重要：当前数据库没有 `verified_at`、`verification_type`、`real_name_verified` 字段，以上为第二阶段拟新增模型；现有能力只能根据审核记录标注为“队伍身份审核”，不能宣称已完成实名认证。

---

## 5. 登录与授权流程

### 5.1 通用授权请求参数

`GET /oauth/authorize` 查询参数（Authorization Code + PKCE）：

| 参数 | 必需 | 说明 |
| --- | --- | --- |
| `response_type` | 是 | 固定 `code` |
| `client_id` | 是 | 平台登记的平台客户端 ID |
| `redirect_uri` | 是 | 必须与登记值逐字符完全匹配 |
| `scope` | 是 | 至少包含 `openid`；O-SIM 默认 `openid osim:identity offline_access` |
| `state` | 是 | 随机、不可预测、一次性校验，建议 ≥ 128 bit，回调必须原样带回并校验 |
| `nonce` | 是 | 随机值，用于校验 ID Token 的 `nonce`，防重放 |
| `code_challenge` | 是 | PKCE 挑战值 |
| `code_challenge_method` | 是 | 固定 `S256`，拒绝 `plain` 与缺失 |
| `prompt` | 否 | `login` 强制重新输入密码；`consent` 强制确认授权；`none` 仅静默检查（需已有会话与授权，否则返回 `login_required`/`consent_required`） |
| `login_hint` | 否 | 可预填登录账号，不保证有效 |
| `max_age` | 否 | 可选，认证时效要求（如需强制近期认证） |

未使用 `response_mode` 时默认 `query`。拒绝 `response_type=token`、`id_token`、混合模式、隐式流程。

### 5.2 网页端推荐流程（O-SIM 后端 BFF 模式）

```mermaid
sequenceDiagram
  autonumber
  participant U as 用户浏览器
  participant W as O-SIM 网页端
  participant S as O-SIM 后端
  participant P as 平台 IdP
  U->>W: 点击“使用校队账号登录”
  W->>S: 发起登录（生成 state/nonce/PKCE）
  S->>S: 在服务端会话保存 state、nonce、code_verifier
  S-->>U: 302 跳转 /oauth/authorize?response_type=code&client_id=...&redirect_uri=...&scope=...&state=...&nonce=...&code_challenge=...&code_challenge_method=S256
  U->>P: GET /oauth/authorize
  alt 已有有效平台登录会话
    P->>P: 免重复输入密码，直接进入授权确认（或已同意则直接授权）
  else 无登录会话
    P-->>U: 显示中文登录页
    U->>P: 提交学号/教练账号 + 密码
    P->>P: verifyPassword + 检查 account_status=enabled
    P->>P: 建立/复用平台会话
    P-->>U: 跳转授权确认页
  end
  U->>P: 确认授权 scope（首次/新增 scope 必须明确同意）
  P-->>U: 302 回调 redirect_uri?code=...&state=...
  U->>S: GET /auth/callback?code=...&state=...
  S->>S: 校验 state 一次性且未过期，取出 nonce/code_verifier
  S->>P: POST /oauth/token（grant_type=authorization_code + code + redirect_uri + code_verifier + 客户端认证）
  P-->>S: access_token、id_token、refresh_token、expires_in、token_type
  S->>S: 校验 id_token 签名/iss/aud/exp/nonce
  S->>P: GET /oauth/userinfo（Bearer access_token）
  P-->>S: sub、account_status、memberships 等
  S->>S: 按 (issuer, sub) 创建或关联游戏账号，签发 O-SIM 自己的游戏会话
  S-->>U: 设置 O-SIM 会话 Cookie 并进入游戏
```

要点：

- 网页端推荐 BFF：浏览器不直接接触 IdP Token；O-SIM 后端持有 Client Secret。
- 回调 `state` 必须与用户浏览器会话绑定，不能把 `code_verifier`/Client Secret 暴露给浏览器。
- 若网关/浏览器已有登录状态，授权页可免重复输入密码，但仍需按 scope 完成首次授权确认。

### 5.3 Windows 客户端流程（系统浏览器 + 统一后端回调 + 深链回传）

推荐方案（不把 Client Secret 放进客户端；**三端统一由 O-SIM 后端创建并保存校队侧 `state`、`nonce`、PKCE `code_verifier`**，设备只持一次性领取凭证）：

```mermaid
sequenceDiagram
  autonumber
  participant U as 用户
  participant D as O-SIM Windows 客户端
  participant B as 系统默认浏览器
  participant S as O-SIM 后端
  participant P as 平台 IdP
  D->>S: 请求启动校队登录（携带设备一次性领取凭证摘要/设备绑定信息）
  S->>S: 生成并保存本次事务：环境、client_id、回调、操作目的、state、nonce、PKCE code_verifier/challenge
  S-->>D: 返回登录入口地址与浏览器事务绑定（不返回 verifier/平台 Token）
  D->>B: 打开系统浏览器到 S 的登录入口
  B->>S: 进入登录发起页
  S-->>B: 302 到 P /oauth/authorize（client_id=<CLIENT_ID_WINDOWS>、state、nonce、code_challenge 等）
  B->>P: 用户登录平台账号（复用已有平台会话可免密）
  P->>U: 确认授权
  P-->>B: 302 到已登记的 Windows 回调地址（O-SIM 服务端 HTTPS 回调）
  B->>S: GET /auth/sztu/windows/callback?code=...&state=...
  S->>S: 校验 state、时效、环境、原客户端并原子消费事务，取出 verifier
  S->>P: 服务端用 code + code_verifier + Client Secret 换 Token
  S->>P: 获取 UserInfo，校验 iss/sub，关联游戏账号
  S-->>B: 显示“请返回 O-SIM”页面，并触发 osim://auth/complete?ticket=<一次性短时票据>
  U->>D: 浏览器唤起客户端
  D->>S: 用一次性 ticket + 原设备证明换取 O-SIM 自身游戏会话
  S-->>D: 游戏会话（平台 Token 不下发客户端）
```

- **关于交接**：Windows 客户端不生成、不保存 `code_verifier`，也不参与平台换码；`state`、`nonce`、`code_verifier` 均在 O-SIM 后端生成、保存与消费。设备仅保存一次性领取凭证/原设备证明，票据建议 60 秒有效、一次使用、绑定设备和事务。
- 客户端不持有平台 Client Secret、不直接访问平台 Token 端点；只持有 O-SIM 自己签发的一次性票据/游戏会话。
- 平台登记的回调地址是 O-SIM 服务端 HTTPS 域名下的回调（不要求本机开端口）。**自定义协议 `osim://auth/complete` 只是游戏后端唤起客户端的地址，不登记为平台 OAuth 回调**，也不传递授权码或平台 Token。
- 如果 O-SIM 选择备选“浏览器展示一致确认码 + 客户端向后端短轮询配对事务”，平台回调地址与换码流程保持不变；平台仍只登记 O-SIM 后端 HTTPS 回调。
- 若将来改为原生 public client 直连（不经游戏后端），需另行评审并保证客户端无 Secret、PKCE S256、回环/安全回调；当前推荐方案不需要 `token_endpoint_auth_method=none`。

### 5.4 Android 客户端流程（系统浏览器 + App Links）

推荐方案与 Windows 类似，且同样由 **O-SIM 后端**统一创建/保存校队侧 `state`、`nonce`、`code_verifier`：

- 系统浏览器打开 O-SIM 后端登录入口，平台回调统一为 O-SIM 后端已登记的 HTTPS 回调（拟议 `G{环境}/auth/sztu/android/callback`）；O-SIM 后端完成换码并校验 `iss`/`sub`/`nonce` 后，再通过已验证的 **HTTPS App Links**（拟议 `W/app/auth/complete`，由 O-SIM 的 `assetlinks.json` 声明包名与签名证书 SHA-256 指纹）或原设备配对事务向应用回传 **60 秒一次性游戏票据**。平台**不登记** App Link 或自定义 scheme 为 OAuth 回调。
- 唤起失败时使用原设备配对短轮询；不降级为任意未验证 scheme，不把平台 Token 或授权码传给客户端。
- 不推荐未验证的自定义 scheme 作为生产方案；测试阶段若使用 `osim://...`，只用于 O-SIM 自己的票据回传，且必须绑定一次性票据、设备证明与有效期；平台侧仍只白名单 HTTPS 后端回调。
- 客户端不内置 Client Secret；Android 正式信任由 O-SIM 的 `assetlinks.json` 与 Release 签名证书保证；平台仅对 O-SIM 后端 HTTPS 回调做精确白名单，不直接校验证书指纹。Debug/Release 签名 SHA-256 指纹由 O-SIM 团队提供，测试签名不加入正式域名信任列表。

### 5.5 客户端注册方案：统一后端 + 每环境独立客户端

接受 O-SIM 建议：**O-SIM 后端统一换码，每个环境登记 3 个 confidential 登录客户端 + 1 个仅状态查询的 confidential 服务客户端**：

| 客户端（每环境） | Client 类型 | 回调地址（拟议，完整 URI 待 O-SIM 提供） | 密钥位置 | 许可调用 |
| --- | --- | --- | --- | --- |
| 网页端 | confidential，网页同源后端 | `W{环境}/auth/sztu/callback`；注销返回 `W{环境}/auth/sztu/signed-out` | O-SIM 服务端 | 换码、刷新自己的授权、UserInfo、内省自己的授权、撤销自己的 Token |
| Windows 端 | confidential，游戏后端代收 | `G{环境}/auth/sztu/windows/callback`；需要退出平台会话时 `G{环境}/auth/sztu/windows/signed-out` | O-SIM 服务端 | 同上（由游戏后端调用；设备深链不作为平台回调） |
| Android 端 | confidential，游戏后端代收 | `G{环境}/auth/sztu/android/callback`；需要退出平台会话时 `G{环境}/auth/sztu/android/signed-out` | O-SIM 服务端 | 同上（由游戏后端调用；App Link 不作为平台回调） |
| 状态查询服务端 | confidential，仅 `client_credentials` | **无回调、无注销返回地址** | O-SIM 服务端 | 仅状态接口（`osim.accounts.read`）；不得调用 UserInfo/内省/撤销用户 Token |

原因：

- 独立登录 Client ID 便于按平台审计、限流、撤销和配置不同回调地址与注销跳转；测试/正式环境分别登记，Client ID/Secret 不跨环境复用。
- 统一由 O-SIM 后端换码可以把 Token、Client Secret、授权同意状态集中管理，降低客户端被逆向/窃取风险；设备深链只接收一次性票据。
- **内省归属**：内省只能由原签发该授权的登录客户端执行（网页/Windows/Android 各自只能内省自己签发的 Token）；状态查询服务客户端仅调用 `/api/osim/v1/accounts/{sub}/status`，不存在跨客户端内省权限。

### 5.6 授权确认与同意

- 用户首次为某 `client_id` 授权某组 scope 时，必须展示中文授权确认页，列明：
  - 应用名称（O-SIM）
  - 请求的权限范围（例如：读取校队账号状态、所属队伍、成员角色及在队状态）
  - 是否申请敏感的真实姓名
  - 允许/拒绝按钮
- 拒绝时回调 `error=access_denied&state=...`，不发放授权码。
- 同意记录按 `(user_id, client_id, scope)` 保存；用户可在平台“已授权应用”页面查看并撤销。撤销后该 Client 的 Refresh Token/Grant 失效，授权码不再可换 Token。
- 不能把勾选同意默认勾选或隐藏真实姓名 scope；敏感 scope 必须单独说明用途。

### 5.7 已有平台登录态复用

- 授权页与平台共用浏览器会话，但现有会话 Cookie 设置为 `SameSite=Strict`。当用户从 O-SIM 跨站跳转到 `/oauth/authorize` 时，浏览器可能不发送严格 Cookie，导致已有登录态无法免密复用。
- 第二阶段实现时应为 OAuth 授权端点提供兼容方案，二选一并在测试中覆盖：
  1. 为 OAuth 路径单独设置一个 `SameSite=Lax`、`HttpOnly`、`Secure` 的会话 Cookie（与现有 Session 记录对应，登出/改密/停用时一并清理）；
  2. 授权端点先重定向到平台同源的登录入口，由该入口读取现有会话并继续授权流程（注意防止开放重定向）。
- 不得为了免密而放宽全站 Cookie 为 `SameSite=None` 或去掉 `HttpOnly`。

---

## 6. Token 设计

### 6.1 Token 类型与有效期

| 项 | 建议值 | 说明 |
| --- | --- | --- |
| 授权码 Authorization Code | 5 分钟，一次使用 | 绑定 client_id、redirect_uri、PKCE challenge、nonce、用户/会话；重复使用拒绝并撤销已签发 Token |
| Access Token | 15 分钟 | 建议 JWT，RS256 签名，含 `iss`、`sub`、`aud`、`client_id`、`scope`、`exp`、`iat`、`jti`；或使用不透明 Token（以 discovery/实现为准，O-SIM 用内省/UserInfo 验证） |
| ID Token | 10 分钟 | 必须 JWT，RS256 签名；含 `iss`、`sub`、`aud`、`exp`、`iat`、`auth_time`、`nonce`，按需含 `at_hash` |
| Refresh Token | 30 天绝对有效期 | 每次使用轮换；旧 Refresh Token 立即失效；检测到已用 Refresh Token 重放时撤销整个 Token Family/Grant |
| 签名算法 | RS256 | ID Token 必须 RS256；Access Token 若为 JWT 同样 RS256；拒绝 `none`/`HS256` 客户端验证 |
| 时钟偏移容忍 | 60 秒 | O-SIM 校验 `exp`/`iat`/`nbf` 时允许 ±60 秒 |
| JWKS 缓存 | 遵循 Cache-Control，建议 1 小时 | 遇到未知 `kid` 时可刷新一次并限频，避免签名密钥轮换失败或 DoS |

### 6.2 Token 交换请求（O-SIM 服务端）

`POST /oauth/token`，`Content-Type: application/x-www-form-urlencoded`

授权码模式（必填：`grant_type`、`code`、`redirect_uri`、`code_verifier`，以及客户端认证）：

- `grant_type=authorization_code`
- `code=<授权码>`
- `redirect_uri=<与授权请求完全一致>`
- `code_verifier=<PKCE 原始 verifier>`
- 客户端认证：confidential 客户端使用 `Authorization: Basic base64(urlencode(client_id):urlencode(client_secret))`（推荐），或 `client_id` + `client_secret` 表单字段；public 客户端仅传 `client_id`。
- 成功响应必须包含 `id_token`（请求包含 `openid` 时）、`access_token`、`token_type`、`expires_in`；授予 `offline_access` 时包含 `refresh_token`。

刷新模式（必填：`grant_type`、`refresh_token`，以及客户端认证；`scope` 可选且不得扩大原授权）：

- `grant_type=refresh_token`
- `refresh_token=<当前 Refresh Token>`
- 客户端认证同上；若使用 public 客户端则传 `client_id`。
- 成功响应必须返回轮换后的新 `refresh_token`（授予 `offline_access` 时）、新 `access_token`、`token_type`、`expires_in`，按 OIDC 规则可返回新 `id_token`；旧 Refresh Token 立即失效。

客户端凭证模式（仅白名单服务端客户端；必填：`grant_type`、`scope`，以及客户端认证）：

- `grant_type=client_credentials`
- `scope=osim.accounts.read`
- 仅对已授权的 confidential 服务客户端开放；不得返回 `id_token`/`refresh_token`，仅返回 `access_token`、`token_type`、`expires_in`、`scope`。

### 6.3 刷新与轮换规则

- 每次刷新必须返回新的 Refresh Token，同时旧 Refresh Token 立即失效。
- 旧 Refresh Token 被再次使用视为重放：撤销该授权对应的全部 Token 并写入安全审计；O-SIM 需引导用户重新登录授权。
- Refresh Token 到期、被撤销、账号停用/密码修改/取消授权后，刷新返回 `invalid_grant`。
- 建议 O-SIM 在 Access Token 剩余 ≤ 2 分钟时主动刷新；刷新失败时不要无限重试，按错误类型处理并降级到游戏自身独立账号/离线能力。
- Refresh Token 存在 O-SIM 服务端加密存储（建议 AES-256-GCM，密钥独立于数据库），不得写入前端本地存储、日志或明文备份。

### 6.4 Token 校验

O-SIM 服务端（或接收 JWT 的资源服务）必须：

1. 从 discovery 读取 `issuer`、`jwks_uri`；通过 HTTPS 获取 JWKS 并缓存（公开可缓存，建议 1 小时，未知 `kid` 限频刷新一次）。
2. 按 `kid` 选择公钥，验证 RS256 签名；禁止接受 `alg=none` 或客户端指定算法。
3. 校验 `iss` 精确等于 Discovery 的 `issuer`；`aud` 包含本客户端或允许的资源标识（适用时校验 `azp`）；`exp`/`iat`/`nbf`（如有）在 ±60 秒时钟偏移内。
4. 校验 scope 包含所需权限；`sub` 存在且非空。
5. ID Token 额外校验 `nonce` 与本次授权一致；需要近期认证时校验 `auth_time`。
6. 获取 UserInfo 后必须校验其 `sub` 与 ID Token/已关联身份的 `sub` 一致；若 UserInfo 返回 `iss`，必须与 Discovery 的 `issuer` 精确一致。
7. 对敏感操作（授予校队身份权益、修改与校队身份绑定的数据、解绑等）以**原登录客户端**内省确认对应授权 `active=true`，并用服务端凭证调用状态接口确认 `account_status=enabled`、`authentication_allowed=true`；涉及队伍权益再确认 `team_access_allowed=true` 与目标队伍关系。不信任超过 15 分钟的旧状态。
8. 若 `profile_revision` 与本地缓存不一致或倒退，先重新获取最新 UserInfo/状态；版本缺失/冲突时不得按旧记录提权。

> 若 Access Token 采用不透明 Token，O-SIM 通过 `POST /oauth/token/introspection`（原登录客户端）或 `GET /oauth/userinfo` 验证，不进行本地 JWT 解析。

### 6.5 注销、撤销与授权取消

- **RP 发起注销**：浏览器跳转（或 POST）`end_session_endpoint`，参数：
  - `id_token_hint`（推荐）
  - `client_id`
  - `post_logout_redirect_uri`（必须登记在白名单；仅浏览器授权客户端可登记）
  - `state`（可选，原样回传）
  - 平台结束当前平台登录会话，并按配置清理/结束当前浏览器 OIDC 会话；具体是否影响其他设备见 §8.4。
- **撤销单个 Token**：`POST /oauth/token/revocation`，参数 `token`、`token_type_hint=refresh_token|access_token`，由**原签发客户端**认证；成功返回 HTTP 200 空响应体（O-SIM 兼容空体与 `{}`）。撤销 Refresh Token 时同时使同 Grant 下 Refresh 失效，Access Token 通过内省立即返回 `active=false`。
- **用户取消授权**：用户在平台“已授权应用”页面撤销后，对应 Grant 全部失效，O-SIM 后续刷新/内省/UserInfo 失败；O-SIM 收到失败后应结束校队身份权益，但可保留游戏存档与独立账号。
- **O-SIM 侧注销**：O-SIM 注销自己的游戏会话后，建议同时调用平台撤销接口撤销其持有的 Refresh Token；默认仅撤销 O-SIM 授权，不影响平台网页会话。是否同时结束平台会话由 O-SIM 注销页产品决定。

---

## 7. 回调地址注册规则与安全校验

- 必须使用 HTTPS；仅本机开发允许 `http://127.0.0.1:<port>/...` 或 `http://localhost:<port>/...` 的 loopback，禁止公网明文 HTTP。
- 精确字符串匹配：协议、主机、端口、路径、尾部斜杠均需一致；不允许通配符 `*`、不允许在登记 URI 中携带查询参数或 fragment。
- **适用范围**：回调地址与注销返回地址的登记要求仅适用于 **3 个浏览器授权客户端**（网页/Windows/Android 的 O-SIM 后端接收端点）；每个此类客户端至少登记：
  - 1 个或多个 `redirect_uris`（O-SIM 后端 HTTPS 回调）
  - 1 个或多个 `post_logout_redirect_uris`（仅当需要平台侧 RP 注销返回时）
- **状态查询服务客户端**（`client_credentials`）**不登记** `redirect_uris` 与 `post_logout_redirect_uris`，不参与浏览器授权、UserInfo、内省或 RP 注销。
- 设备自定义协议（如 `osim://auth/complete`）、Android App Link（`W/app/auth/complete`）及 O-SIM 自家配对/令牌领取地址不登记为平台 OAuth 回调，也不得作为平台授权跳转的目标。
- 不允许开放重定向：授权请求中 `redirect_uri` 未精确匹配时，平台**不得**跳转到该地址，应在平台页面显示错误。
- 测试环境与正式环境的回调地址分开登记；不得把正式环境 Client ID/Secret 用于测试环境。
- 回调地址变更需走管理员/安全审批并记录审计；紧急封禁客户端可立即停用。
- Android App Links 需提供包名与签名证书 SHA-256 指纹（Debug/Release 分开），由 O-SIM 侧发布 `assetlinks.json`；平台仅白名单 HTTPS 回调域名。
- 回调响应严禁缓存：`Cache-Control: no-store`。

### 7.1 应用注册字段（平台侧）

| 字段 | 说明 |
| --- | --- |
| `client_id` | 平台生成或登记的稳定 ID，例如 `osim-web-prod`、`osim-windows-prod`、`osim-android-prod` |
| `client_name` | 展示名称，如“O-SIM 网页端” |
| `client_type` | `confidential` / `public` |
| `token_endpoint_auth_method` | `client_secret_basic`（推荐）或 `none` |
| `client_secret` | 仅 confidential；创建/轮换时通过安全渠道一次性交付，平台只存强哈希 |
| `redirect_uris` | 浏览器授权客户端的精确白名单数组；服务客户端为空 |
| `post_logout_redirect_uris` | 浏览器授权客户端的注销后跳转白名单；服务客户端为空 |
| `allowed_scopes` | 登录客户端 `openid osim:identity offline_access`（`profile` 可选、`osim:real_name` 单独审批）；服务客户端仅 `osim.accounts.read` |
| `status` | `active` / `disabled` |
| 联系人/环境 | 负责人、环境（test/prod）、申请原因 |

---

## 8. 认证方式与授权范围

### 8.1 客户端认证

- Confidential 客户端：`client_secret_basic` 优先；若使用 `client_secret_post` 需确保日志不打印表单；Client Secret 至少 256 bit 随机数，仅存哈希，支持轮换与双密钥过渡期。
- Public 客户端（如选择原生直连）：`token_endpoint_auth_method=none`，必须配合 PKCE S256、精确回调白名单与短时 Token；不得分发 Client Secret。
- 客户端凭证模式仅对白名单 confidential 客户端开放，scope 仅限 `osim.accounts.read`。

### 8.2 PKCE

- 所有授权请求强制 `code_challenge_method=S256`；`plain`、缺失或长度不合规返回 `invalid_request`。
- 授权码绑定 `code_challenge` 与 `client_id`、`redirect_uri`；换取 Token 时必须校验 `code_verifier`，否则返回 `invalid_grant`。
- 授权码一次有效；重复使用/重放触发已签发 Token 撤销与安全日志。

### 8.3 允许登录的账号范围（建议，待确认）

| 账号情况 | 是否允许认证 | 返回状态 | 说明 |
| --- | --- | --- | --- |
| 学生 `account_status=enabled`，`member_status=active/trial/inactive` | 允许 | `account_status=enabled`，对应成员状态 | 非在役为退队/毕业，取消校队权益但不删游戏存档；试训是否可用校队权益由 O-SIM 决定 |
| 学生 `pending`/`rejected`/`disabled` | 拒绝 | 登录页明确提示对应中文错误 | 不发放授权码 |
| 教练 `account_status=enabled`（队长/教练/赛训组） | 允许（建议） | `member_role` 对应，`member_status=active` | 教练职位身份由 `member_role` 区分 |
| 管理员 `administrator` | **默认拒绝** | 仅 `access_denied`（`error_description` 说明管理员账号不支持登录该应用） | 管理员身份不自动获得 O-SIM 权限；如需接入另行审批 |
| 不存在账号 | 拒绝 | 通用登录失败提示 | 不泄露账号是否存在 |
| 已撤销 O-SIM 授权 | 旧 Token 失效 | `invalid_grant` / 授权页重新同意 | 可重新授权，不自动恢复旧 Token |

### 8.4 触发授权撤销/重新认证的事件

- 用户修改密码、管理员重置密码：撤销该用户全部 OIDC Grant/Refresh Token；对应旧登录客户端内省立即返回 `active=false`（即使账号状态仍为 `enabled`）；下次需用新密码重新认证。
- 管理员停用账号：撤销全部 OIDC Grant/Refresh Token，平台会话失效；后续授权/登录/刷新立即失败；旧登录客户端内省返回 `active=false`。
- 用户取消某客户端授权：仅该客户端 Grant 失效；其他已授权客户端不受影响。用户取消某客户端授权后重新授权，不恢复旧 Token。
- 管理员启用账号：不恢复旧 Token，需重新登录授权。
- 普通平台退出：仅结束当前浏览器会话/当前设备关联的平台会话，不批量撤销其他设备的已授权 Token（与 O-SIM “普通退出只影响当前设备”约定一致）；用户可在“已授权应用”中撤销其他客户端。密码修改/重置/停用与安全事件才执行全量撤销。
- 旧授权失效判定：内省必须由原签发登录客户端执行，并在密码修改/重置/停用/取消授权后立即返回 `active=false`；状态接口 `account_status=enabled` 只说明账号可用，不能证明某客户端授权仍有效。

---

## 9. 密钥与配置管理

- OIDC 私钥（JWKS 中的私钥部分）与 Client Secret **禁止**写入 Git、文档、聊天消息或镜像层；生产/测试使用不同密钥。
- 秘密应保存在部署平台的 Secret 管理或权限受限的持久化卷（文件权限 0600），由环境变量提供路径或内容；项目现有 `APP_INTEGRATION_SECRET` 仅服务手表集成，不与 OIDC 私钥混用。
- 支持签名密钥轮换：JWKS 可同时发布多个公钥（按 `kid`）；先发布新公钥一段时间，再切换签发，最后移除旧公钥。
- Client Secret 轮换：支持新旧两个 Secret 短期并存，或直接停用旧 Secret 并通知 O-SIM 更新。
- 生产环境关闭调试日志与详细错误堆栈；不记录 `code`、`access_token`、`refresh_token`、`id_token`、`client_secret`、密码。
- 环境变量模板见 [config.example.env](config.example.env)，所有值均为占位符。
