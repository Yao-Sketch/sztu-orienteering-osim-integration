# 安全、隐私与数据授权边界

## 1. 立即生效的红线（双方必须遵守）

- 不向 O-SIM 提供整个用户数据库，不开放数据库连接。
- 不向 O-SIM 传输、同步或校验明文密码。
- 不导出密码哈希、Session Token、审计日志原始数据。
- 不允许 O-SIM 复用平台登录接口代收校队密码再转发登录。
- O-SIM 客户端不持有校队管理系统管理员权限。
- 不把 OIDC 私钥、Client Secret、Webhook 密钥、生产密钥硬编码进客户端、仓库、文档或容器镜像。
- 不在文档、聊天、Git 中写真实账号密码、Key、生产隐私数据。
- 不返回身份证号、证件照、人脸/生物特征、实名原始材料、家庭住址、健康资料、手机号/联系方式、学号。
- 不将管理员 `administrator` 身份自动映射为 O-SIM 管理员或教练。
- 不按真实姓名、学号、手机号、邮箱自动合并 O-SIM 与校队账号；只能以 `(issuer, sub)` 关联，已有独立账号绑定必须经用户明确操作与验证。

## 2. 现有系统安全基线

已经存在：

- 密码使用 `scryptSync` + 16 字节随机盐 + 64 字节输出，校验使用 `timingSafeEqual`。
- Session Token 32 字节密码学随机，数据库仅存 SHA-256；Cookie 为 `HttpOnly` + `SameSite=Strict`，HTTPS 部署可加 `Secure`。
- 写操作做 Origin/Host 同源校验；统一安全响应头与严格 CSP。
- 账号状态每次请求都会从数据库重新校验（停用会删除 Session）。
- 修改密码/重置密码/停用账号会删除该用户全部 Session。
- JSON 请求体限制 1 MB；文件上传限制与 PDF 类型校验；接口错误不暴露堆栈。
- 手表集成凭证使用 AES-256-GCM 加密，密钥来自环境变量或本地生成文件。

当前不足（第二阶段 OIDC 上线前必须补齐或评估）：

- 无登录限流、失败锁定、验证码或异常登录审计告警。
- 无 OIDC/OAuth 服务端，无签名密钥管理与轮换机制。
- 无独立“授权同意/撤销”页面与 OIDC 审计事件。
- Session Cookie `SameSite=Strict` 与跨站跳转授权页存在兼容问题，需单独处理（见 `authentication.md` §5.7）。
- 无 HSTS 等可由反向代理补充的安全头；需确认生产反向代理配置。
- 无 MFA（可选，不在第一阶段范围）。
- 用户无自助注销/会话管理列表，无法查看已授权应用。
- `users.updated_at` 受登录影响，不能直接用于安全敏感变更检测。

## 3. 推荐架构的安全控制

### 3.1 协议与令牌

- 强制 Authorization Code + PKCE S256；拒绝隐式流程、`response_type=token`、PKCE `plain`。
- 授权码 5 分钟、一次使用；重复使用触发 Token 撤销与告警。
- `state` 绑定浏览器会话、`nonce` 绑定 ID Token，校验失败拒绝。
- ID Token 与 JWT Access Token 使用 RS256；O-SIM 校验签名、`iss`、`aud`、`exp`、`nbf`、`kid`；禁止接受 `alg=none` 或由客户端指定算法。
- Refresh Token 每次轮换，重用检测撤销整个 Grant；服务端加密保存，不写日志。
- 敏感/动态响应一律 `Cache-Control: no-store`（Token、授权码重定向、UserInfo、内省、撤销、会话结束、状态查询）；Discovery/JWKS 可公开缓存并遵循 `Cache-Control`。
- 密码修改、重置、账号停用、取消授权后，原登录客户端内省旧授权必须立即返回 `active=false`；状态接口 `account_status=enabled` 不代表某客户端授权仍有效。普通平台退出仅影响当前设备会话，不批量撤销其他设备授权。
- Token/授权码禁止出现在 URL 日志、错误上报、Referer；回调页设置 `Referrer-Policy: no-referrer`、`Cache-Control: no-store`。
- 所有 Cookie 使用 `Secure`（生产）、`HttpOnly`、合适的 `SameSite`；OIDC 会话 Cookie 与平台普通会话分开路径/属性时须保持同源校验。
- Access Token 采用短时效 + 原登录客户端内省 + 服务状态接口校验；敏感操作实时复核，状态接口可查账号但不能替代授权内省。

### 3.2 客户端与回调

- 回调地址精确匹配、HTTPS（仅本地 loopback 例外）；禁止通配符与开放重定向。
- 客户端按平台分开登记（每环境 3 个登录客户端 + 1 个状态查询服务客户端），便于撤销与限流；Secret 仅存哈希，支持轮换。
- Windows/Android 使用系统浏览器；客户端不内置 Client Secret；推荐 O-SIM 服务端换取 Token 后下发 60 秒一次性票据。
- 三端校队侧 `state`、`nonce`、`code_verifier` 统一由 **O-SIM 后端** 创建、保存、消费；设备只保存一次性领取凭证/原设备证明，不接触 `code_verifier` 或平台 Token。
- 平台只登记 O-SIM 后端 HTTPS 回调与注销返回地址；Windows `osim://`、Android App Link（`W/app/auth/complete`）及 O-SIM 自家令牌领取地址不登记为平台 OAuth 回调。Android App Links 使用 `assetlinks.json` 绑定包名与签名证书指纹；Windows 深链只接收一次性票据，不接受 Token/授权码。
- 状态查询服务客户端无浏览器回调、无注销返回地址，不能调用 UserInfo/内省/撤销用户 Token。
- 内省只能由原签发登录客户端执行；跨客户端内省不开放，避免授权边界扩散。
- O-SIM 游戏会话 Cookie/本地会话独立设置安全属性（HttpOnly、Secure、SameSite，桌面/移动端使用系统安全存储）；游戏侧独立封禁仍然有效。

### 3.3 OIDC Provider 运行安全

- 签名私钥不落 Git；生产/测试分离；文件权限 0600 或放 Secret Manager；支持多 `kid` 轮换与紧急吊销。
- Client Secret 至少 256 bit 随机，数据库只存强哈希；交付仅一次，经安全渠道。
- 授权页/同意页做点击劫持防护（现有 `X-Frame-Options: DENY`、CSP `frame-ancestors 'none'` 保持）；登录表单防 CSRF/暴力破解；错误提示不枚举账号。
- 限流维度：IP、账号、客户端、`sub`；429 返回 `Retry-After`；采用可解释的退避与告警，防止分布式撞库（后续可加验证码/风险评分）。对校园共享出口/后端共享出口不以低阈值纯 IP 限流阻断，登录失败以账号+IP 退避为主；服务客户端出口 IP 可登记白名单（待 O-SIM 提供）。
- 输入校验：`redirect_uri` 精确匹配；`scope` 白名单；拒绝重复参数、超长参数、非法编码；`sub` 格式校验。
- 审计日志（写入现有 `audit_logs` 或新增安全日志，不记明文 Token/密码）：
  - OIDC 客户端登记/修改/停用/Secret 轮换
  - 用户授权同意/拒绝/撤销
  - 账号停用/启用、密码修改/重置、成员状态/角色变更
  - 登录失败/限流触发/授权码重放/Refresh Token 重用/签名校验失败
  - 可信操作人、时间（北京时间/UTC 存储）、客户端、结果、原因
- 依赖安全：锁定 OIDC 库版本，CI 增加依赖漏洞扫描（若引入 npm 依赖）；关注 Node 版本与 `node:sqlite` 升级。

## 4. 隐私与数据最小化

### 4.1 数据边界

| 数据 | 是否提供给 O-SIM | 说明 |
| --- | --- | --- |
| `sub` / `user_id` | 是（必要） | Opaque 随机 ID，不含学号/姓名 |
| 账号状态、成员状态、角色、队伍标识/名称 | 是（必要） | 用于身份与权限判断 |
| 昵称、头像 | 可选，当前为 `null` | 需产品确认是否新增 |
| 真实姓名、实名状态详情 | 默认不提供；敏感 scope 单独授权 | 仅必要业务场景；真实姓名≠正式实名 |
| 学号、手机号、联系方式、性别、年级 | 否 | 不开放 |
| 身份证号/照片、人脸、实名原始材料、住址、健康 | 否 | 系统本身也不采集 |
| 考勤、训练、成绩、积分、身体指标 | 否 | 第一阶段明确不开放 |
| 密码/哈希/Session/审计日志 | 否 | 永不提供 |

### 4.2 授权同意

- 首次授权必须明确展示应用名称、scope、用途；敏感 scope（`osim:real_name`）单独说明并默认不勾选。
- 用户可查看并撤销对 O-SIM 的授权；撤销后刷新/内省/UserInfo 立即失败（Access Token 通过内省/状态校验）。
- 平台与 O-SIM 各自保存必要的授权/登录记录；不把数据用于未告知用途。
- 数据保留：平台保留账号与业务审计不低于现有校规/法规要求；O-SIM 保留游戏数据由 O-SIM 自行声明。退队/毕业不自动删除 O-SIM 存档。

### 4.3 日志与凭据

- 禁止日志打印：密码、密码哈希、Session Token、Authorization Header、Client Secret、授权码、Access/Refresh/ID Token、Webhook 签名密钥、私钥。
- 错误信息不向 O-SIM 暴露内部 SQL、堆栈、文件路径、其他用户信息；内部日志可按脱敏后记录事件 ID。
- 测试凭据与 Client Secret 通过安全渠道单独交接，不写入文档、Git、普通聊天消息；发现泄露立即轮换/撤销。
- 测试与生产完全隔离：独立数据目录/数据库、独立域名、独立密钥、独立 Client ID、虚构测试用户；不得用真实队员账号联调。

## 5. 威胁场景与应对摘要

| 威胁 | 应对 |
| --- | --- |
| 授权码被截获 | PKCE S256 + 短时效（5 分钟）+ 一次使用 + 精确回调 |
| CSRF/登录固定 | `state` 校验、会话绑定、同意页防 CSRF |
| ID Token 重放/伪造 | `nonce`、RS256 验签、`iss`/`aud`/`exp` 校验、JWKS 缓存与 `kid` |
| Refresh Token 泄露 | 服务端加密、轮换、重用检测撤销 Grant、最短存储范围 |
| 开放重定向/恶意回调 | 精确白名单、不合法时不重定向到用户提供地址 |
| 客户端逆向窃取 Secret | 客户端不放 Secret；服务端换码 + 一次性深链票据；native 使用 PKCE public client |
| 账号撞库/暴力破解 | 限流、失败退避、告警、后续可加验证码/MFA |
| 停用/退队后继续使用 | 短 Access Token + 刷新/内省/状态校验 + 可选 Webhook + 关键操作重校验 |
| 跨账号数据串号 | 所有查询按 `(issuer, sub)` 或当前 Token `sub` 隔离；禁止用前端传入的 user_id 直接越权查询 |
| 平台故障影响单机 | O-SIM 本地离线优先，刷新失败不清存档，离线模式不依赖平台 API |
| 管理员权限扩散 | 管理员账号默认拒绝登录 O-SIM；O-SIM 管理员独立授权 |
| 密钥泄露 | 不入库不入仓、权限受限、可轮换、泄露即吊销并审计 |

## 6. 合规与审批要求

- 接入生产前需负责人明确批准，并完成双方联合验收（见 `testing.md`）。
- 生产数据库结构变更、正式配置修改、公网接口开放必须走第二阶段评审与备份流程；第一阶段未执行任何此类操作。
- 若未来新增正式实名认证，必须单独做隐私影响评估，只保存验证结果与审计引用，不在本系统存储证件原文/人脸。
