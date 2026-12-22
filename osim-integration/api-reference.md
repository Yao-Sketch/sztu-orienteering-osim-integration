# 接口参考（第一阶段设计草案）

> 所有域名、Client ID、Token 均为占位符或虚构示例。标准 OIDC 端点路径以 `/.well-known/openid-configuration` 为准；以下路径为建议值。错误格式：标准 OAuth/OIDC 端点遵循 RFC 6749/6750；自定义 `/api/osim/v1/` 统一使用 `{ "error": "中文说明", "code": "错误码", "details": 可选 }`。

## 0. 公共约定

- 传输：仅 HTTPS（测试环境本地/隔离环境可按部署配置 HTTP，但生产必须 HTTPS）。
- 请求体：
  - 授权端点为浏览器 GET 跳转；
  - Token/撤销/内省为 `application/x-www-form-urlencoded`；
  - 自定义 API 默认 JSON 响应，无请求体 GET。
- 响应：`Cache-Control: no-store`；不得缓存 Token、授权码、UserInfo、状态接口响应。
- 客户端认证：confidential 客户端推荐 `Authorization: Basic base64(urlencode(client_id):urlencode(client_secret))`；也支持表单 `client_id`/`client_secret`。public 客户端仅传 `client_id` + PKCE。
- `iss`：固定为 `https://<PLATFORM_PUBLIC_ORIGIN>`（无尾部 `/`）。
- 版本：OIDC 标准端点不带版本号，遵循协议版本；自定义 API 前缀 `/api/osim/v1`，破坏性变更启用 `/api/osim/v2`，旧版本至少保留 6 个月并发送 `Deprecation`/`Sunset` 响应头。
- 新增字段向后兼容：O-SIM 应忽略未知字段；平台不得删除或改变既有字段语义，只能新增可选字段。
- 日志：双方均不得记录密码、授权码、Access/Refresh/ID Token、Client Secret 明文。

---

## 1. 服务发现 `GET /.well-known/openid-configuration`

- 地址：`https://<PLATFORM_PUBLIC_ORIGIN>/.well-known/openid-configuration`
- 方法：`GET`
- 认证：无（公开）
- 请求头：`Accept: application/json`
- 返回字段：见 `authentication.md` §2.1（`issuer`、各端点、支持的 scope/claims/算法、`code_challenge_methods_supported`、`osim_api_version` 等）。
- 成功示例：HTTP 200，JSON 对象，见 `authentication.md`。
- 失败：HTTP 404/5xx 平台错误 JSON（非标准端点）或网络错误。
- 权限：公开。
- 限流：建议每 IP 120 次/分钟。
- 超时/重试：超时 5 秒；可对网络错误/5xx 指数退避重试（最多 3 次）；缓存响应（遵循 `Cache-Control`，默认建议 1 小时）。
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
- 限流：建议每 IP 120 次/分钟。
- 超时/重试：5 秒；缓存至 `Cache-Control` 指定时间，遇到未知 `kid` 可强制刷新一次并限频。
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
- 登录失败防护：同一账号+IP 15 分钟内连续失败 5 次后临时限制/退避；OAuth 端点不得被用作账号枚举工具。
- 限流：授权端点建议每 IP 60 次/分钟；登录提交 10 次/分钟/IP，5 次/15 分钟/账号+IP 失败后退避（返回 429 页面）。
- 超时/重试：浏览器交互不自动重试；用户在页面手动重试；O-SIM 生成新的 `state`/`nonce`/PKCE 后重新发起。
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
- 请求参数（按 grant_type）：
  - `authorization_code`：`grant_type=authorization_code`、`code`、`redirect_uri`、`code_verifier`（必填，S256）、`client_id`（public 必填）。
  - `refresh_token`：`grant_type=refresh_token`、`refresh_token`、`scope`（可选，不得超过原授权范围）、`client_id`（public 必填）。
  - `client_credentials`：`grant_type=client_credentials`、`scope=osim.accounts.read`（仅白名单服务端客户端）。
- 返回字段（成功）：
  - `access_token`：访问令牌（JWT 或不透明，按 discovery/实现约定）
  - `token_type`：`Bearer`
  - `expires_in`：秒，建议 `900`
  - `id_token`：OIDC ID Token（授权码/刷新且带 `openid` 时；刷新响应可按 OIDC 规则返回）
  - `refresh_token`：刷新令牌（授予 `offline_access` 时；每次刷新返回新值）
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
- 限流：建议每客户端 60 次/分钟，每 IP 120 次/分钟；连续失败退避。
- 超时/重试：O-SIM 服务端超时建议 10 秒。**授权码与 Refresh Token 请求不要自动盲目重试**（一次性凭证）：超时/5xx 时先查询/重新发起登录；授权码重放会触发撤销。可对明确未收到响应的幂等只读请求重试；刷新令牌若已轮换需使用新值，遇到重放错误必须重新授权。网络重试最多 1 次且仅限连接建立失败/明确 502/503/504 且请求尚未被处理的场景，并记录审计。
- 版本：OIDC 标准端点。

---

## 5. UserInfo `GET|POST /oauth/userinfo`

- 地址：`https://<PLATFORM_PUBLIC_ORIGIN>/oauth/userinfo`
- 方法：`GET` 或 `POST`（`Authorization: Bearer`；POST 可不带 body 或 `application/x-www-form-urlencoded`）
- 请求头：`Authorization: Bearer <access_token>`、`Accept: application/json`
- 返回字段：取决于授权 scope，见 `user-fields.md`：
  - `sub`
  - `osim:identity`：`user_id`、`account_status`、`real_name_verified`、`updated_at`、`profile_revision`、`memberships[]`
  - `profile`：`nickname`、`avatar_url`
  - `osim:real_name`：`real_name`、`verification_type`、`verified_at`
- 成功示例（HTTP 200，虚构）：

```json
{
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
- 限流：建议每 `sub` 120 次/分钟、每 IP 240 次/分钟。
- 超时/重试：O-SIM 超时 5 秒；GET 可对网络错误/5xx 指数退避重试最多 2 次（250ms、1s），401/403 不重试，应刷新 Token 或重新授权。
- 版本：OIDC 标准 UserInfo；字段只增不减。

---

## 6. 内省 `POST /oauth/token/introspection`

- 地址：`https://<PLATFORM_PUBLIC_ORIGIN>/oauth/token/introspection`
- 方法：`POST`，`application/x-www-form-urlencoded`
- 认证：confidential 客户端（Client Secret Basic 推荐）；**不向 public 客户端开放**。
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

- 无效/过期/撤销时返回 HTTP 200 `{ "active": false }`（不泄露原因）。
- 失败：`invalid_client`（401）、`invalid_request`（400）、429。
- 权限：仅能查询本客户端签发/授权范围内的 Token；跨客户端查询返回 `active:false` 或拒绝。O-SIM 服务端若使用同一 Client 签发则直接查询；如多客户端签发，可通过账号状态 API 做补充校验（见 §9）。
- 限流：每客户端 120 次/分钟。
- 超时/重试：5 秒；GET 语义可重试，POST 幂等查询可对 5xx 重试最多 2 次；401 检查客户端认证。
- 版本：RFC 7662 标准端点。

---

## 7. 撤销 `POST /oauth/token/revocation`

- 地址：`https://<PLATFORM_PUBLIC_ORIGIN>/oauth/token/revocation`
- 方法：`POST`，`application/x-www-form-urlencoded`
- 认证：对应客户端（confidential 用 Basic；public 传 `client_id`）。
- 请求参数：`token`、`token_type_hint=refresh_token|access_token`（可选）。
- 成功返回：HTTP 200 空对象或 `{ "revoked": true }`（建议标准 200 空响应体/`{}`；RFC 7009 对未知 Token 也返回 200，避免探测）。
- 失败：`invalid_client`（401）、`invalid_request`（400）、`unsupported_token_type`（400）。
- 权限：仅能撤销本客户端持有的 Token；撤销 Refresh Token 应使同 Grant 的派生 Token 失效或不可刷新。
- 限流：每客户端 60 次/分钟。
- 超时/重试：5 秒；网络错误可重试最多 2 次（撤销幂等）。
- 版本：RFC 7009 标准端点。

---

## 8. 结束会话 `GET|POST /oauth/session/end`

- 地址：`https://<PLATFORM_PUBLIC_ORIGIN>/oauth/session/end`
- 方法：浏览器顶层 `GET`（也支持 POST）。
- 认证：浏览器平台会话；可带 `id_token_hint` 校验客户端与用户。
- 参数：
  - `id_token_hint`（推荐）
  - `client_id`
  - `post_logout_redirect_uri`（必须在登记白名单中）
  - `state`（可选）
- 成功：清除平台登录会话/OIDC 会话，302 跳转到登记过的 `post_logout_redirect_uri`（带原 `state`）；未登记或未提供时显示中文“已退出”页面。
- 失败：非法 `post_logout_redirect_uri` 不跳转，显示错误页/400；不泄露其他用户信息。
- 限流：每 IP 60 次/分钟。
- 超时/重试：浏览器交互不重试；O-SIM 侧注销后本地清理游戏会话，不依赖 IdP 成功才清理本地会话。
- 版本：OIDC RP-Initiated Logout。

---

## 9. 自定义账号状态查询 `GET /api/osim/v1/accounts/{sub}/status`

- 地址：`https://<PLATFORM_PUBLIC_ORIGIN>/api/osim/v1/accounts/{sub}/status`
- 方法：`GET`
- 认证：O-SIM 服务端使用 `client_credentials` 获取的 Bearer Token，scope 必须包含 `osim.accounts.read`；**不接受用户 Access Token**。
- 请求头：`Authorization: Bearer <service_token>`、`Accept: application/json`
- 路径参数：`sub`（32 位十六进制或按 opaque 字符串校验，URL 编码）。
- 返回字段：
  - `sub`
  - `account_status`：`enabled`|`disabled`|`pending`|`rejected`|`deactivated`
  - `authentication_allowed`：布尔
  - `team_access_allowed`：布尔（是否存在可用的在役/试训/在职教练 membership；不等于具体业务权限）
  - `profile_revision`：整数
  - `profile_updated_at`：ISO 8601 UTC
  - `checked_at`：ISO 8601 UTC
- 成功示例（HTTP 200，虚构）：

```json
{
  "sub": "0123456789abcdef0123456789abcdef",
  "account_status": "enabled",
  "authentication_allowed": true,
  "team_access_allowed": true,
  "profile_revision": 7,
  "profile_updated_at": "2026-09-01T02:00:00Z",
  "checked_at": "2026-12-22T08:00:00Z"
}
```

- 不存在的 `sub`：HTTP 404 `ACCOUNT_NOT_FOUND`（统一格式）。
- 失败示例（HTTP 403）：

```json
{
  "error": "服务凭证权限不足。",
  "code": "FORBIDDEN"
}
```

- 权限：仅白名单 confidential 客户端凭证且 scope 包含 `osim.accounts.read`；不返回姓名、学号、联系方式、完整成员列表或业务数据。
- 限流：每客户端 300 次/分钟；可按 `sub` 维度 60 次/分钟。
- 超时/重试：5 秒；5xx/网络错误指数退避重试最多 2 次；404/403 不重试。
- 版本：`/api/osim/v1`。字段只增不减；若新增 membership 明细接口另开版本/端点，不复用本接口扩大敏感数据。

---

## 10. 健康检查 `GET /api/health`（既有）

- 地址：`https://<PLATFORM_PUBLIC_ORIGIN>/api/health`
- 方法：`GET`，公开，无认证
- 返回：`{ "status": "ok", "timeZone": "Asia/Shanghai" }`
- 用途：O-SIM 可探测平台可用性，但**不得因该接口短暂不可用而影响离线单机功能**；建议超时 2 秒，不频繁轮询。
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
