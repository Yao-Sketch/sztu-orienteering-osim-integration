# 接口参考（第一阶段设计草案）

> 所有域名、Client ID、Token 均为占位符或虚构示例。标准 OIDC 端点路径以 `/.well-known/openid-configuration` 为准；以下路径为建议值。错误格式：标准 OAuth/OIDC 端点遵循 RFC 6749/6750；自定义 `/api/osim/v1/` 统一使用 `{ "error": "中文说明", "code": "错误码", "details": 可选 }`。

## 0. 公共约定

- 传输：仅 HTTPS（测试环境本地/隔离环境可按部署配置 HTTP，但生产必须 HTTPS）。
- 请求体：
  - 授权端点为浏览器 GET 跳转；
  - Token/撤销/内省为 `application/x-www-form-urlencoded`；
  - 自定义 API 默认 JSON 响应，无请求体 GET。
- 响应缓存：
  - **敏感/动态响应** `Cache-Control: no-store`：Token、授权码重定向、UserInfo、内省、撤销、会话结束、账号状态查询；不得缓存。
  - **公开静态元数据**：Discovery 与 JWKS 可公开缓存并返回 `Cache-Control`（建议 `public, max-age=3600`），遵循缓存头；未知 `kid` 可限频刷新。
- 限流补充：以下为初始建议值，待隔离测试环境与 O-SIM 联合压测确认；共享校园出口/后端出口不得被低阈值 IP 限流一刀切，登录失败防护以账号+IP 为主，客户端维度限流按 `client_id` 计。
- 客户端认证：confidential 客户端推荐 `Authorization: Basic base64(urlencode(client_id):urlencode(client_secret))`；也支持表单 `client_id`/`client_secret`。public 客户端仅传 `client_id` + PKCE。
- 内省归属于原签发登录客户端；状态查询服务客户端仅调用 `/api/osim/v1/accounts/{sub}/status`，不得内省用户 Token。
- `iss`：固定为 `https://<PLATFORM_PUBLIC_ORIGIN>`（无尾部 `/`）；ID Token 的 `iss` 必须与 Discovery 的 `issuer` 精确一致；UserInfo 返回 `iss`，O-SIM 校验其与 Discovery 精确一致且 `sub` 与 ID Token/已关联身份一致。
- 版本：OIDC 标准端点不带版本号，遵循协议版本；自定义 API 前缀 `/api/osim/v1`，破坏性变更启用 `/api/osim/v2`，旧版本至少保留 6 个月并发送 `Deprecation`/`Sunset` 响应头。
- 新增字段向后兼容：O-SIM 应忽略未知字段；平台不得删除或改变既有字段语义，只能新增可选字段。
- 日志：双方均不得记录密码、授权码、Access/Refresh/ID Token、Client Secret 明文。

---

## 1. 服务发现 `GET /.well-known/openid-configuration`

- 地址：`https://<PLATFORM_PUBLIC_ORIGIN>/.well-known/openid-configuration`
- 方法：`GET`
- 认证：无（公开）
- 请求头：`Accept: application/json`
- 返回字段：见 `authentication.md` §2.1（`issuer`、各端点、支持的 scope/claims/算法、`osim_service_scopes_supported`、`code_challenge_methods_supported`、`osim_api_version` 等）。
- 成功示例：HTTP 200，JSON 对象，见 `authentication.md`。
- 失败：HTTP 404/5xx 平台错误 JSON（非标准端点）或网络错误。
- 权限：公开。
- 限流：建议每 IP 600 次/分钟。
- 超时/重试：超时 5 秒；可对网络错误/5xx 指数退避重试（最多 3 次）；响应可公开缓存（遵循 `Cache-Control`，建议 1 小时）。
- 版本：路径为 OIDC 标准发现地址，无 `/v1`；响应中 `osim_api_version` 标识自定义 API 版本。

---

## 2. JWKS `GET /oauth/jwks`

- 地址：`https://<PLATFORM_PUBLIC_ORIGIN>/oauth/jwks`
- 方法：`GET`
- 认证：无（公开公钥）
- 请求头：`Accept: application/json`
- 返回字段：`keys[]`，每个 JWK 至少含 `kty`、`kid`、`use=sig`、`alg=RS256`、`n`、`e`；轮换期间可多个公钥。
- 成功示例：

```json
{
  "keys": [
    {
      "kty": "RSA",
      "kid": "osim-idp-2026-01",
      "use": "sig",
      "alg": "RS256",
      "n": "<虚构的公钥模数>",
      "e": "AQAB"
    }
  ]
}
```

- 失败：HTTP 5xx。
- 权限：公开。
- 限流：建议每 IP 600 次/分钟。
- 超时/重试：5 秒；响应可公开缓存（`Cache-Control`，建议 1 小时）；遇到未知 `kid` 可强制刷新一次并限频。
- 版本：不随 `/api/osim/v1` 版本变化；密钥通过 `kid` 演进。

---

## 3. 授权端点 `GET /oauth/authorize`

- 地址：`https://<PLATFORM_PUBLIC_ORIGIN>/oauth/authorize`
- 方法：`GET`（浏览器顶层跳转）
- 认证：依赖平台浏览器会话；未登录时展示登录页（或重定向到同源登录入口）。
- 请求头：浏览器标准头；不要求 Bearer。
- 查询参数：

| 参数 | 必需 | 说明 |
| --- | --- | --- |
| `response_type` | 是 | `code` |
| `client_id` | 是 | 登记客户端 ID |
| `redirect_uri` | 是 | 必须与登记值完全一致 |
| `scope` | 是 | 空格分隔；必须含 `openid`；O-SIM 建议 `openid osim:identity offline_access` |
| `state` | 是 | 防 CSRF，原样回传 |
| `nonce` | 是 | ID Token 防重放，原样写入 ID Token |
| `code_challenge` | 是 | PKCE S256 challenge |
| `code_challenge_method` | 是 | 必须 `S256` |
| `prompt` | 否 | `login` / `consent` / `none` |
| `max_age` | 否 | 秒；0 表示强制重新认证 |
| `login_hint` | 否 | 登录账号提示 |

- 成功：
  - 直接 302 回调 `redirect_uri?code=<一次性授权码>&state=<原 state>`；
  - 或先展示中文登录页/授权确认页，用户完成后 302 回调。
  - 授权码示例：`code=osim_ac_<虚构>`。
- 失败：
  - 若 `client_id`/`redirect_uri` 不合法：**不得重定向**，在平台页面返回 HTTP 400 JSON/HTML 错误 `invalid_request` / `invalid_redirect_uri`。
  - 若可安全重定向：302 到 `redirect_uri?error=<oauth_error>&error_description=<说明>&state=<原 state>`。例如用户拒绝：`error=access_denied`；未登录且 `prompt=none`：`login_required`；未授权且 `prompt=none`：`consent_required`；账号停用：`access_denied`（`error_description` 给出中文原因，不泄露不存在账号细节）。
- 权限：用户只能授权自己账号；不返回密码错误详情以外的账号信息。
- 登录失败防护：同一 `(登录账号 + IP)` 15 分钟内连续失败 5 次后临时限制/退避；不以共享校园出口 IP 做低阈值阻断，IP 维度仅设高上限（初始建议 600 次/分钟，登录提交失败按账号+IP+全局告警监控）；OAuth 端点不得被用作账号枚举工具。
- 限流：授权页面/跳转建议每 IP 300 次/分钟；登录提交每 IP 初始上限 600 次/分钟（防止校园 NAT 误伤），失败 5 次/15 分钟按账号+IP 退避（返回 429 页面并带 `Retry-After`）。
- 超时/重试：浏览器交互不自动重试；用户在页面手动重试；O-SIM 重新发起时由**游戏后端**重新生成并保存新的 `state`/`nonce`/PKCE，不重用旧事务。
- 版本：OIDC 标准端点；scope/claim 按 discovery 声明。

---

## 4. Token 端点 `POST /oauth/token`

- 地址：`https://<PLATFORM_PUBLIC_ORIGIN>/oauth/token`
- 方法：`POST`
- 请求头：
  - `Content-Type: application/x-www-form-urlencoded`
  - `Accept: application/json`
  - confidential 客户端：`Authorization: Basic <base64(client_id:client_secret)>`
- 认证方式：客户端认证（confidential）或 `client_id` + PKCE（public）。
- 请求参数（按 `grant_type` 分组，必填要求彼此独立）：
  - **`authorization_code`**（必填：`grant_type`、`code`、`redirect_uri`、`code_verifier`；客户端认证由 Basic/`client_secret` 或 public `client_id` 提供）：`grant_type=authorization_code`、`code`、`redirect_uri`、`code_verifier`（必须为 PKCE S256 verifier）、public 客户端 `client_id`。
  - **`refresh_token`**（必填：`grant_type`、`refresh_token`；客户端认证同上）：`grant_type=refresh_token`、`refresh_token`；`scope` 可选且不得超过原授权范围；public 客户端 `client_id`。
  - **`client_credentials`**（必填：`grant_type`、`scope`；客户端认证同上）：`grant_type=client_credentials`、`scope=osim.accounts.read`（仅白名单状态查询服务端客户端，不得返回 `id_token`/`refresh_token`）。
- 返回字段（成功）：
  - `access_token`：访问令牌（JWT 或不透明，按 discovery/实现约定）
  - `token_type`：`Bearer`
  - `expires_in`：秒，建议 `900`
  - `id_token`：**授权码首次交换在包含 `openid` 时必须返回**（ID Token，RS256 JWT）；刷新响应带 `openid` 时可按 OIDC 规则返回新 ID Token；`client_credentials` 不返回
  - `refresh_token`：授权码交换在授予 `offline_access` 时返回；**刷新成功时必须返回轮换后的新值**（`client_credentials` 不返回）
  - `scope`：实际授予的 scope
- 成功示例（授权码交换，虚构值）：

```json
{
  "access_token": "<虚构访问令牌>",
  "token_type": "Bearer",
  "expires_in": 900,
  "refresh_token": "<虚构刷新令牌>",
  "id_token": "<虚构JWT>",
  "scope": "openid osim:identity offline_access"
}
```

- 失败示例（HTTP 400）：

```json
{
  "error": "invalid_grant",
  "error_description": "授权码无效、已过期或已被使用。"
}
```

- 常见错误：`invalid_request`（400）、`invalid_client`（401，按规范可为 400，本项目统一 401 + `WWW-Authenticate`）、`invalid_grant`（400）、`unauthorized_client`（400）、`unsupported_grant_type`（400）、`invalid_scope`（400）、`rate_limit_exceeded`（429）。完整见 `error-codes.md`。
- 权限：只能使用本客户端对应的授权码/Refresh Token；不能跨客户端使用。
- 限流：建议每客户端 600 次/分钟，每 IP 600 次/分钟；按客户端连续失败退避，支持 O-SIM 服务端出口白名单（待提供 IP）。初始值待联合压测确认。
- 超时/重试：O-SIM 服务端超时建议 10 秒。**授权码与 Refresh Token 请求不要自动盲目重试**（一次性凭证）：超时/5xx 时先查询/重新发起登录；授权码重放会触发撤销；刷新结果不明不重放旧 Refresh Token，重新授权。仅明确连接失败且请求尚未处理的场景可最多重试 1 次，并记录审计（不含 Token）。
- 版本：OIDC 标准端点。

---

## 5. UserInfo `GET|POST /oauth/userinfo`

- 地址：`https://<PLATFORM_PUBLIC_ORIGIN>/oauth/userinfo`
- 方法：`GET` 或 `POST`（`Authorization: Bearer`；POST 可不带 body 或 `application/x-www-form-urlencoded`）
- 请求头：`Authorization: Bearer <access_token>`、`Accept: application/json`
- 返回字段：取决于授权 scope，见 `user-fields.md`：
  - `iss`：必须返回并与 Discovery 的 `issuer` 精确一致
  - `sub`：必须与 ID Token/已关联身份的 `sub` 一致
  - `osim:identity`：`user_id`（同 `sub`）、`account_status`、`real_name_verified`（布尔，必返）、`updated_at`、`profile_revision`（账号级单调，必返）、`memberships[]`（同一 `(school_id, team_id)` 最多一条当前记录）
  - `profile`：`nickname`、`avatar_url`（可选，当前均为 `null`）
  - `osim:real_name`：`real_name`、`verification_type`、`verified_at`（未授权时省略；当前首期不申请）
- 成功示例（HTTP 200，虚构，`profile_revision=7` 与状态接口示例同版本）：

```json
{
  "iss": "https://<PLATFORM_PUBLIC_ORIGIN>",
  "sub": "0123456789abcdef0123456789abcdef",
  "user_id": "0123456789abcdef0123456789abcdef",
  "account_status": "enabled",
  "real_name_verified": false,
  "updated_at": 1797926400,
  "profile_revision": 7,
  "memberships": [
    {
      "school_id": "sztu",
      "school_name": "深圳技术大学",
      "team_id": "sztu-orienteering",
      "team_name": "深圳技术大学定向越野队",
      "member_id": "0123456789abcdef0123456789abcdef",
      "member_role": "member",
      "member_status": "active",
      "joined_on": "2024-09-01",
      "ended_on": null
    }
  ]
}
```

> 同一 `(school_id, team_id)` 若出现重复/冲突，或 `profile_revision` 缺失/倒退，O-SIM 不得按数组顺序提权；应暂停该队权益并重新调用 UserInfo/状态接口。

- 失败：
  - 401 `invalid_token`：Token 缺失/过期/签名无效/被撤销/账号停用；
  - 403 `insufficient_scope`：Token 未授予所需 scope；
  - 429 `rate_limit_exceeded`。
- 失败示例（HTTP 401，带 `WWW-Authenticate: Bearer error="invalid_token"`）：

```json
{
  "error": "invalid_token",
  "error_description": "访问令牌无效或已过期。"
}
```

- 权限：只能访问当前 Access Token 所属用户；不能查询其他用户。
- 限流：建议每 `sub` 120 次/分钟、每客户端 600 次/分钟、每 IP 600 次/分钟（初始值，待压测确认）。
- 超时/重试：O-SIM 超时 5 秒；GET 可对网络错误/5xx 指数退避重试最多 2 次（250ms、1s），401/403 不重试，应刷新 Token 或重新授权。
- 版本：OIDC 标准 UserInfo；字段只增不减。响应 `Cache-Control: no-store`。

---

## 6. 内省 `POST /oauth/token/introspection`

- 地址：`https://<PLATFORM_PUBLIC_ORIGIN>/oauth/token/introspection`
- 方法：`POST`，`application/x-www-form-urlencoded`
- 认证：**仅原签发该授权的登录客户端**（confidential，Client Secret Basic 推荐）；服务状态查询客户端不得内省用户 Token，也不开放跨客户端内省；不向 public 客户端开放（除非后续单独评审）。
- 请求参数：`token=<待查询 Token>`，`token_type_hint=access_token|refresh_token`（可选）。
- 成功返回（RFC 7662，虚构）：

```json
{
  "active": true,
  "scope": "openid osim:identity offline_access",
  "client_id": "osim-web-test",
  "sub": "0123456789abcdef0123456789abcdef",
  "iss": "https://<PLATFORM_PUBLIC_ORIGIN>",
  "aud": "osim-web-test",
  "exp": 1797927300,
  "iat": 1797926400,
  "token_type": "Bearer"
}
```

- 无效/过期/已撤销/授权已失效时返回 HTTP 200，且**只要求** `{ "active": false }`（不要求其他字段，不泄露原因）。密码修改/重置、账号停用、取消授权后，旧授权即使对应账号仍为 `enabled`，内省也必须返回 `active=false`。
- 失败：`invalid_client`（401）、`invalid_request`（400）、429 `rate_limit_exceeded`。
- 权限：只能查询**本客户端自己签发/持有**的 Token；跨客户端查询不得返回 `active=true`（按无效处理或拒绝）。用户 Token 内省结果只证明该客户端授权状态，不替代状态接口的账号/成员状态查询。
- 限流：建议每客户端 600 次/分钟、每 IP 600 次/分钟（初始值，待压测确认）。
- 超时/重试：5 秒；内省为幂等查询，可对 5xx 重试最多 2 次；401 检查客户端认证。
- 版本：RFC 7662 标准端点；响应 `Cache-Control: no-store`。

---

## 7. 撤销 `POST /oauth/token/revocation`

- 地址：`https://<PLATFORM_PUBLIC_ORIGIN>/oauth/token/revocation`
- 方法：`POST`，`application/x-www-form-urlencoded`
- 认证：对应客户端（confidential 用 Basic；public 传 `client_id`）；仅可撤销本客户端自己的 Token。
- 请求参数：`token`、`token_type_hint=refresh_token|access_token`（可选）。
- 成功返回：**HTTP 200 空响应体**（标准兼容；未知 Token 也返回 200 避免探测）。O-SIM 应同时兼容空响应体和 `{}`。
- 失败：`invalid_client`（401）、`invalid_request`（400）、`unsupported_token_type`（400）、429 `rate_limit_exceeded`。
- 权限：仅能撤销本客户端持有的 Token；撤销 Refresh Token 应使同 Grant 的 Refresh 失效、Access Token 通过内省立即返回 `active=false`。
- 限流：建议每客户端 120 次/分钟、每 IP 600 次/分钟。
- 超时/重试：5 秒；网络错误可重试最多 2 次（撤销幂等）。
- 版本：RFC 7009 标准端点；响应 `Cache-Control: no-store`。

---

## 8. 结束会话 `GET|POST /oauth/session/end`

- 地址：`https://<PLATFORM_PUBLIC_ORIGIN>/oauth/session/end`
- 方法：浏览器顶层 `GET` 跳转（也支持 `POST`，参数可放 `application/x-www-form-urlencoded` 请求体或查询串）。
- 认证：浏览器平台会话；可带 `id_token_hint` 校验客户端与用户。仅浏览器授权客户端可调用/登记注销返回地址；状态查询服务客户端无注销返回地址。
- 参数：
  - `id_token_hint`（推荐）
  - `client_id`
  - `post_logout_redirect_uri`（必须在客户端登记的 `post_logout_redirect_uris` 白名单中）
  - `state`（可选，原样回传）
- 成功：结束当前平台登录会话/当前浏览器 OIDC 会话；若提供已登记 `post_logout_redirect_uri` 则 302 跳转并带原 `state`，否则显示中文“已退出”页面。
- 失败：非法 `post_logout_redirect_uri` 不跳转，显示错误页/400；不泄露其他用户信息；429 `rate_limit_exceeded`（限流）；`invalid_request`（参数错误）。
- 限流：建议每 IP 300 次/分钟。
- 超时/重试：浏览器交互不重试；O-SIM 侧注销后先清理本地游戏会话/撤销自身 Refresh Token，不依赖平台注销成功才清理本地会话。
- 版本：OIDC RP-Initiated Logout；敏感响应 `Cache-Control: no-store`。

---

## 9. 自定义账号状态查询 `GET /api/osim/v1/accounts/{sub}/status`

- 地址：`https://<PLATFORM_PUBLIC_ORIGIN>/api/osim/v1/accounts/{sub}/status`
- 方法：`GET`
- 认证：O-SIM **专用状态查询服务客户端**使用 `client_credentials` 获取的 Bearer Token，scope 必须包含 `osim.accounts.read`；**不接受用户 Access Token**，该服务客户端不得调用 UserInfo/内省/撤销。
- 请求头：`Authorization: Bearer <service_token>`、`Accept: application/json`
- 路径参数：`sub`（32 位十六进制或按 opaque 字符串校验，URL 编码），仅查询 O-SIM 本端已核验并关联的主体。
- 返回字段：
  - `sub`
  - `account_status`：`enabled`|`disabled`|`pending`|`rejected`|`deactivated`
  - `authentication_allowed`：布尔（账号是否允许校队认证）
  - `team_access_allowed`：布尔（是否存在可用的在役/试训/在职教练 membership；不等于具体业务权限）
  - `profile_revision`：**账号级单调整数**，与 UserInfo 返回同一版本，资料/账号/角色/成员/实名变更递增，普通登录不递增
  - `profile_updated_at`：ISO 8601 UTC，资料最后变更时间（不是 `checked_at`）
  - `checked_at`：ISO 8601 UTC，仅表示本次检查时间
- 成功示例（HTTP 200，虚构，与 UserInfo 同主体同版本 `profile_revision=7`）：

```json
{
  "sub": "0123456789abcdef0123456789abcdef",
  "account_status": "enabled",
  "authentication_allowed": true,
  "team_access_allowed": true,
  "profile_revision": 7,
  "profile_updated_at": "2026-12-22T08:00:00Z",
  "checked_at": "2026-12-22T08:05:00Z"
}
```

> 状态接口 `authentication_allowed=true` 只表示账号可用，不能证明某客户端的授权仍有效；授权有效性必须由原登录客户端内省确认。旧授权在改密/重置/停用/撤权后内省必须为 `active=false`，即使这里的 `account_status` 仍为 `enabled`。

- 不存在的 `sub`：HTTP 404，统一格式示例：

```json
{
  "error": "未找到该账号。",
  "code": "ACCOUNT_NOT_FOUND"
}
```

- 失败示例（HTTP 403）：

```json
{
  "error": "服务凭证权限不足。",
  "code": "FORBIDDEN"
}
```

- 其他失败：400 `VALIDATION_ERROR`/`INVALID_SUBJECT`；401 `UNAUTHORIZED`/`INVALID_TOKEN`；429 `RATE_LIMITED`（带 `Retry-After`）；500 `INTERNAL_ERROR`；503 `SERVICE_UNAVAILABLE`。完整见 `error-codes.md`。
- 权限：仅白名单 confidential 状态查询服务客户端凭证且 scope 包含 `osim.accounts.read`；不返回姓名、学号、联系方式、完整成员列表或业务数据。
- 限流：初始建议每服务客户端 600 次/分钟、每 `sub` 60 次/分钟（支持 O-SIM 合并同授权并发查询；数值待压测确认）。
- 超时/重试：5 秒；500/503/网络错误指数退避重试最多 2 次；400/401/403/404 不重试。
- 版本：`/api/osim/v1`。字段只增不减；若新增 membership 明细接口另开版本/端点，不复用本接口扩大敏感数据；响应 `Cache-Control: no-store`。

---

## 10. 健康检查 `GET /api/health`（既有）

- 地址：`https://<PLATFORM_PUBLIC_ORIGIN>/api/health`
- 方法：`GET`，公开，无认证
- 返回：`{ "status": "ok", "timeZone": "Asia/Shanghai" }`
- 用途：O-SIM 可探测平台可用性，但**不得因该接口短暂不可用而影响离线单机功能**；建议超时 2 秒，不频繁轮询。
- 限流：建议每 IP 60 次/分钟。
- 版本：既有非版本化内部接口，保持兼容。

---

## 11. 错误响应示例汇总

标准 OAuth 端点错误：

```json
{
  "error": "invalid_grant",
  "error_description": "授权码已过期或已被使用。"
}
```

自定义 API 错误：

```json
{
  "error": "未找到该账号。",
  "code": "ACCOUNT_NOT_FOUND"
}
```

授权端点重定向错误：

```text
https://<OSIM_WEB_ORIGIN>/auth/sztu/callback?error=access_denied&error_description=<URL编码说明>&state=<原state>
```

完整错误码见 [error-codes.md](error-codes.md)。
