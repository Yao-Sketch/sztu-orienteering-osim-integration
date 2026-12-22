# 错误码与处理建议

## 1. 约定

- 标准 OIDC/OAuth 端点返回 RFC 6749/6750 风格 JSON：`{ "error": "...", "error_description": "..." }`；授权端点错误可重定向为 `?error=...&error_description=...&state=...`。
- 自定义 `/api/osim/v1/` 接口沿用平台风格：`{ "error": "中文说明", "code": "大写错误码", "details": 可选 }`。
- `error_description` 仅用于人类排查，O-SIM 逻辑应依据 `error`/`code` 判断，不解析中文文案。
- 所有错误响应不得包含堆栈、SQL、Token、密码或其他用户信息。
- 内省端点对无效/过期/已撤销/授权失效的 Token 返回 HTTP 200 `{ "active": false }`（只要求 `active` 字段）；自定义 API 的 404 统一使用 `ACCOUNT_NOT_FOUND`；管理员拒绝登录 O-SIM 统一使用 OAuth `access_denied`（不使用独立 `ADMIN_NOT_ALLOWED` 错误码）。

## 2. OAuth/OIDC 标准错误（授权、Token、UserInfo、内省、撤销）

| error | 典型 HTTP / 场景 | 含义 | O-SIM 处理建议 |
| --- | --- | --- | --- |
| `invalid_request` | 400；授权参数缺失/重复/非法 | 请求格式或参数不合法（如缺少 PKCE、response_type 不支持、redirect_uri 与登记不一致等） | 不重试；修正客户端实现/配置 |
| `invalid_redirect_uri` | 400（平台页面，不重定向） | 回调地址未登记或格式非法 | 核对白名单与配置，勿自动重试 |
| `unauthorized_client` | 400 | 客户端无权使用该 grant/scope/回调 | 检查客户端登记与 scope 审批 |
| `access_denied` | 授权回调；403 场景 | 用户拒绝授权、账号不可用（停用/管理员不允许等） | 显示中文提示；不要循环弹登录 |
| `login_required` | 授权回调 / `prompt=none` | 当前无有效平台登录会话 | 重新引导普通授权流程；`prompt=none` 场景改用交互式登录 |
| `consent_required` | 授权回调 / `prompt=none` | 用户尚未同意所需 scope | 引导交互式授权确认页 |
| `interaction_required` | 授权回调 | 需要用户交互（如补全登录/二次确认） | 重新引导交互式流程 |
| `invalid_scope` | 400 | 请求了不支持/未审批的 scope | 修正 scope；真实姓名 scope 需单独申请 |
| `invalid_client` | 401（带 `WWW-Authenticate`） | 客户端认证失败/Client Secret 错误或已轮换 | 检查服务端凭证；不要泄露 Secret；必要时轮换 |
| `invalid_grant` | 400（Token/内省/刷新场景） | 授权码无效/过期/已用、PKCE 校验失败、Refresh Token 无效/过期/重用、账号停用/密码修改/授权撤销导致 Grant 失效 | 授权码场景重新发起登录；刷新场景要求用户重新校队登录；不自动高频率重试 |
| `unsupported_grant_type` | 400 | grant_type 不支持 | 修正请求；只使用授权码/刷新/客户端凭证 |
| `invalid_token` | 401（UserInfo 等资源接口，带 `WWW-Authenticate`） | Access Token 缺失/过期/签名或格式无效/被撤销/账号停用 | 尝试刷新一次；刷新失败则重新授权；离线游戏不受影响 |
| `insufficient_scope` | 403（UserInfo 等） | Token 缺少接口所需 scope | 重新授权申请对应 scope；`osim:real_name` 需用户同意 |
| `unsupported_token_type` | 400（撤销端点） | token_type_hint 不支持 | 不传 hint 或改为 `access_token`/`refresh_token` |
| `rate_limit_exceeded` | 429，带 `Retry-After` | 请求过于频繁/失败次数过多 | 按 `Retry-After` 指数退避；不要并发重试；前端提示稍后再试 |
| `server_error` | 500/503 | 平台内部错误/暂时不可用 | 指数退避重试只读/可重试操作；避免重复提交一次性凭证；离线模式兜底 |
| `temporarily_unavailable` | 503 | 认证服务暂时不可用 | 稍后重试；不要清除本地游戏存档 |

## 3. 自定义 API 错误码（`/api/osim/v1/...`）

| HTTP | code | 含义 | 请求频率/重试 |
| --- | --- | --- | --- |
| 400 | `VALIDATION_ERROR` / `INVALID_SUBJECT` | 参数格式非法（如 `sub` 不符合约定） | 不重试，修正请求 |
| 401 | `UNAUTHORIZED` / `INVALID_TOKEN` | 缺少或无效的服务端 Bearer Token | 重新获取 client_credentials Token；不循环重试 |
| 403 | `FORBIDDEN` / `INSUFFICIENT_SCOPE` | 客户端未授权或 scope 不含 `osim.accounts.read` | 检查客户端登记/scope 审批 |
| 404 | `ACCOUNT_NOT_FOUND` | `sub` 对应账号不存在（或已物理删除的教练） | 不重试；按账号不存在处理，不自动删除游戏存档 |
| 429 | `RATE_LIMITED` | 超过频率限制 | 按 `Retry-After` 退避 |
| 500 | `INTERNAL_ERROR` | 平台内部错误 | 指数退避重试最多 2 次；持续失败告警并保持离线能力 |
| 503 | `SERVICE_UNAVAILABLE` | 平台维护/暂时不可用 | 退避重试；不影响离线单机 |

## 4. 现有平台登录接口错误（参考，不供 O-SIM 直接调用）

O-SIM 不调用平台 `/api/auth/login`，以下仅用于理解登录页行为与联调排查：

| HTTP | code | 含义 |
| --- | --- | --- |
| 400 | `VALIDATION_ERROR` | 参数校验失败（学号/密码/姓名等格式） |
| 401 | `INVALID_CREDENTIALS` | 登录账号或密码不正确 |
| 403 | `ACCOUNT_PENDING` | 注册申请等待教练审核 |
| 403 | `ACCOUNT_REJECTED` | 注册申请被拒（消息可能带原因） |
| 403 | `ACCOUNT_DISABLED` | 账号已停用，请联系管理员 |
| 401 | `UNAUTHORIZED` | 其他非启用状态/会话无效 |
| 403 | `FORBIDDEN` | 权限不足或跨站请求被拒绝 |
| 409 | `CONFLICT` | 资源冲突（如重复学号） |
| 429 | `RATE_LIMITED`（第二阶段新增） | 登录尝试过于频繁 |

## 5. 第二阶段新增建议错误码（OIDC 登录/授权交互）

| 场景 | 建议 `error`（重定向/页面） | 建议 `error_description` | 说明 |
| --- | --- | --- | --- |
| 账号停用 | `access_denied` | 账号已停用，请联系管理员。 | 不发放授权码；不泄露其他信息 |
| 账号待审核 | `access_denied` | 注册申请正在等待教练审核。 | 同上 |
| 注册被拒 | `access_denied` | 注册申请未通过。 | 同上 |
| 管理员尝试授权 | `access_denied` | 管理员账号不支持登录该应用。 | 避免管理员身份进入游戏 |
| 用户拒绝 scope | `access_denied` | 用户未同意授权。 | 不发放 Token |
| 授权码重放 | Token 返回 `invalid_grant`（并撤销相关 Token） | 授权码已使用或无效。 | 记录安全审计 |
| Refresh Token 重用 | Token 返回 `invalid_grant`（并撤销整个 Grant） | 刷新令牌无效，请重新登录。 | 记录安全审计 |
| 授权已撤销 | Token/UserInfo 返回 `invalid_grant` / `invalid_token` | 授权已撤销，请重新授权。 | O-SIM 降级校队权益，不删存档 |
| 请求限流 | HTTP 429 `rate_limit_exceeded` 或平台页面提示 | 请求过于频繁，请稍后再试。 | 带 `Retry-After` |
