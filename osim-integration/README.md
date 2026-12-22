# O-SIM 统一账号系统对接报告（第一阶段调研与接口设计草案）

> 状态：**第一阶段完成，已收到 O-SIM 反馈 v1.1 并按 A2 八项修订文档，详见 [FEEDBACK_RESPONSE.md](FEEDBACK_RESPONSE.md)；待负责人确认后进入第二阶段实现**  
> 编写日期：2026-12-22  
> 调研对象：校队竞训平台（SZTU Orienteering，仓库 `D:\code\sztu_orienteering`）  
> 交付对象：校队管理系统负责人、O-SIM 开发 Agent  
> 重要边界：本资料为只读调查与设计草案。**未修改生产数据库、未重置任何账号密码、未修改正式配置、未开放公网接口、未新增运行时代码。**

---

## 0. 协作维护约定（2026-12-22 起）

- 本资料包所在公开仓库 `Yao-Sketch/sztu-orienteering-osim-integration` 由校队平台侧与 O-SIM 侧**共同维护**：技术决策、接口协议、字段约定、测试结论和开发进度直接在本仓库更新，不再仅靠聊天或单独文件传递。
- 双方指定人员/Agent 均以仓库 `main` 最新内容为准；修改前先拉取最新内容，涉及接口破坏性变更、字段语义调整或安全边界变更时，先提交文档变更并说明影响，双方确认后再进入实现。
- 文档修改与决策记录使用清晰提交说明；不覆盖对方未完成的修改；有分歧时在对应文档中标记“待确认/替代方案”并说明理由。
- 仓库内禁止提交真实账号密码、Client Secret、私钥、Token、真实队员隐私数据或生产环境密钥；测试凭据仍通过安全渠道交接。
- 当前仍处于第一阶段接口收口阶段；任何开发、生产环境、客户端登记与上线动作均以双方负责人明确授权为准。
- O-SIM 开发 Agent 的最新处理提示词见 [HANDOFF_PROMPT_V2.md](HANDOFF_PROMPT_V2.md)。

---

## 1. 一页结论

### 1.1 现有系统真实情况

| 项目 | 结论 |
| --- | --- |
| 前端 | 原生 HTML/CSS/JavaScript 单页应用，无前端框架、无构建步骤，文件位于 `src/public/` |
| 后端 | Node.js ≥ 22.5（Docker 与 CI 使用 Node 24），仅使用内置 `node:http`、`node:crypto`、`node:sqlite`、`node:test`；**无 Express/Koa 等 Web 框架，无任何 npm 依赖** |
| 数据库 | 单文件 SQLite（`node:sqlite`），WAL 模式，开启外键；默认 `APP_DATA_DIR/app.sqlite` |
| 后端 API | **有独立 JSON API**，统一前缀 `/api/`，前端静态文件和后端 API 由同一 Node 进程提供 |
| 部署 | 本地 `npm start`；Docker；Docker Compose；Render Blueprint（Docker + 持久化磁盘）；GitHub Actions CI。仓库未写死生产域名 |
| HTTPS | 代码支持 HTTPS 反向代理部署（`COOKIE_SECURE=true`、`APP_PUBLIC_ORIGIN`），但**生产公网域名与实际 HTTPS 状态在仓库中无法确认**，需负责人提供 |
| 身份认证服务 | **没有独立身份认证服务**，没有 OIDC/OAuth 2.0 服务端，没有 JWT 签发能力 |
| 第三方身份平台 | 用户登录**不使用**任何第三方身份平台；仅跑步数据导入存在出站的高驰 COROS MCP OAuth 和佳明 API Key，与本次统一认证无关 |
| 登录方式 | 学生用 **12 位学号 + 密码**；教练/管理员用管理员创建的 **登录账号 + 密码**；无手机号、邮箱、微信登录，无短信验证码 |
| 会话 | 随机 32 字节不透明 Session Token，数据库存 SHA-256；HttpOnly + SameSite=Strict Cookie；固定 12 小时；**无 Refresh Token/JWT** |
| 永久用户标识 | `users.id`，16 字节随机数转 32 位十六进制字符串，主键，创建后不随学号/姓名/密码/队伍变化 |
| 密码 | Node `crypto.scryptSync` + 16 字节随机盐 + 64 字节派生值，常量时间比较；存为 `scrypt$salt$hash` |
| 角色体系 | `student`（学生/队员）、`coach`（教练，`position` 为 队长/教练/赛训组）、`administrator`（账号管理员，独立于业务教练） |
| 队伍/学校 | **没有学校表、队伍表、多队伍成员关系表**；当前产品只面向深圳技术大学定向越野队这一隐含单队伍 |
| 实名认证 | **没有正式实名认证功能**，不采集身份证号、证件照、人脸等。当前只有学生自行填写姓名 + 教练审核注册/资料修改，只能算“队伍身份审核” |
| 昵称/头像 | **不支持**，`users` 表无昵称、头像字段；个人主页使用姓名、性别、年级、角色等 |
| 账号停用/恢复 | 管理员可停用/重新启用学生和教练账号；停用会删除该用户全部现有会话；没有用户自助注销/删除账号功能 |
| 多设备登录 | 支持同一账号同时存在多个 Session，但无设备列表、无单设备下线、无会话管理接口 |
| 限流 | **当前没有登录限流、验证码、登录失败锁定或通用 API 限流** |
| 环境隔离 | 代码可通过环境变量接入不同数据目录，但**没有正式的开发/测试/正式三套已部署环境**；仅在本地有 `data/`、`data-manual/` 测试库与内存测试库 |

### 1.2 推荐方案

**推荐：在现有校队管理系统内新增标准 OIDC Provider 模块，作为统一身份认证中心；O-SIM 注册为独立接入应用，采用 Authorization Code + PKCE S256。**

- 身份中心 `issuer`：`<PLATFORM_PUBLIC_ORIGIN>`（正式地址待负责人确认，不在仓库中猜测）。
- 永久身份：`sub = users.id`（32 位小写十六进制、全局不透明、永不重复分配）。学号 `login_id` 可被教练修改，**不能**作为 subject。
- 客户端：网页端、Windows 端、Android 端分别登记独立 Client ID 与精确回调地址；**应用密钥只放在 O-SIM 服务端**，Windows/Android 使用系统浏览器登录，不内置任何保密密钥。
- 实现组件：第二阶段优先引入成熟维护的 Node OIDC Provider 库（如 `oidc-provider`，具体版本在实施时锁定并写入依赖锁文件）并配 SQLite adapter；不自行从零实现密码学与 OAuth 状态机。若引入依赖不可行，再采用第 2 节所述兼容替代方案。
- 最小授权范围：默认只申请 `openid osim:identity offline_access`；`profile` 可选；真实姓名属于敏感字段，单独使用 `osim:real_name` 范围并需用户单独同意，默认不授予。
- 第一阶段同步能力：登录/刷新时实时查询 + Token 短期有效（Access Token 15 分钟）+ 关键操作前调用账号状态/内省校验。Webhook 作为可选增强放在后续阶段。

### 1.3 当前能力清单

#### 已实现

- 学生学号注册、密码登录、待审核/拒绝/停用状态控制。
- 管理员创建/编辑/停用教练账号、重置学生密码、查看账号管理日志。
- 教练审核学生注册、审核资料修改申请、切换成员状态（在役/非在役/试训）。
- 随机 Session Cookie 登录、退出当前会话；改密/重置密码/停用账号时清除该用户全部会话。
- 密码 scrypt 加盐哈希、常量时间比较；角色权限区分。
- 操作日志（账号类/业务类）与基础安全响应头。
- 已有高驰 OAuth 客户端接入经验（动态客户端注册、PKCE S256、state、AES-256-GCM 加密凭证、refresh token 轮换），可复用于工程约束，但**不是身份提供方**。
- 单机离线游戏不受管理系统可用性影响由 O-SIM 自行保证；本系统不会向游戏开放数据库。

#### 需要新增（第二阶段）

1. OIDC Provider：discovery、授权页、Token、UserInfo、JWKS、注销、Token 撤销、内省；登录/授权同意页；客户端注册与回调白名单。
2. 稳定的资料版本/更新时间字段，避免把“登录时间”误当成“资料变更时间”。
3. 正式身份核验状态模型：区分自填、队伍审核、正式实名认证；当前真实状态全部为未完成正式实名认证。
4. 多租户/多队伍可扩展的数据契约：先以配置化单学校单队伍返回 `memberships` 数组，后续扩展学校/队伍/成员关系表。
5. 账号状态/成员状态变更、密码变更、授权撤销与 OIDC Token/Grant 失效的联动。
6. 认证接口限流、失败锁定、审计事件、OIDC 密钥管理与轮换。
7. 隔离的 O-SIM 测试环境、虚构测试用户、安全凭据交接流程。

#### 暂时不支持或不在第一阶段范围

- 正式实名认证（身份证/证件照/人脸/学信网等任何外部核验）。
- 用户自助注销账号、账号注销后的数据保留/匿名化流程。
- 昵称、头像（可先返回 `null`，或后续单独加字段）。
- 一个账号同时属于多个学校/队伍的正式数据结构（接口契约先按数组设计）。
- Webhook 实时推送（可选后续阶段）。
- 手机号/邮箱/验证码/第三方社交登录。
- 向 O-SIM 开放考勤、训练量、训练成绩、身体指标、积分、比赛等业务数据。

---

## 2. 推荐认证方案与替代方案

### 2.1 推荐方案：内置标准 OIDC Provider

在现有 Node 进程内挂载 OIDC 端点，复用现有账号密码校验和 Session：

- 继续使用现有 `authenticatePassword`/`verifyPassword` 校验校队账号密码，不向 O-SIM 传输密码或密码哈希。
- 授权页复用现有登录表单/会话，已有有效平台登录状态时可免重复输入密码，只需确认授权。
- O-SIM 只拿到授权码、Token 和授权范围内的 UserInfo。
- O-SIM 是独立应用，维护自己的游戏账号、游戏会话和离线单机能力；校队身份失效不会删除游戏存档。
- 优点：标准协议、兼容网页/桌面/移动；有成熟组件和测试向量；后续可接其他学校/队伍系统。
- 代价：需要新增 npm 依赖、SQLite OIDC 存储表、密钥文件/持久化、登录同意页、限流与安全测试；需更新 Docker 构建（增加依赖安装）。

> 说明：当前仓库零 npm 依赖且 Docker 未执行 `npm install`。第二阶段引入认证组件时必须同步更新 `package.json`、锁文件、Dockerfile 与 CI，并在测试中覆盖升级路径。

### 2.2 兼容替代方案（仅当引入 OIDC Provider 库受阻）

可实现 **OAuth 2.0 Authorization Code + PKCE S256 最小子集**，保留相同的 `issuer`、`sub`、scope、UserInfo、JWKS、内省和撤销接口，但需自行实现并经过额外安全评审：

- 不推荐自行编写完整 OIDC；若只能自定义，至少保持字段和端点与 OIDC 兼容，并明确暂不支持的能力（例如标准动态发现中的部分字段）。
- 迁移方式：O-SIM 始终通过 `discovery_url` 获取端点，不硬编码路径；后续替换为完整 OIDC Provider 时对 O-SIM 保持 `issuer`/`sub` 不变即可平滑迁移。
- 无论采用哪种方案，都禁止标题所述六类违规对接方式（数据库直连、密码同步、哈希导出、客户端内置密钥等）。

### 2.3 现有第三方 OAuth 经验

`src/modules/integrations/coros.js` 已实现出站 OAuth 2.0 客户端：动态客户端注册、PKCE S256、一次性 state、回调校验、AES-256-GCM 凭证存储、refresh token 轮换与撤销。**注意：本系统是被授权方（客户端），不是身份提供方**，相关代码只能作为实现风格参考，不能直接当作 OIDC 服务端使用。

---

## 3. 文档导航

| 文件 | 内容 |
| --- | --- |
| [architecture.md](architecture.md) | 现有技术架构、部署、数据模型、目标架构、第二阶段改造清单、多学校/多队伍演进 |
| [authentication.md](authentication.md) | 推荐 OIDC 方案、登录授权时序图、各客户端流程、issuer/subject、Token 策略、PKCE、回调注册、密钥管理 |
| [user-fields.md](user-fields.md) | 字段映射、现有支持情况、必要/可选/敏感分级、scope、claim 说明、多队伍结构与虚构示例 |
| [api-reference.md](api-reference.md) | 每个接口的地址、方法、参数、认证、返回、错误、限流、超时重试、版本兼容 |
| [account-sync.md](account-sync.md) | 密码/资料/实名/队伍/状态变更同步、最大生效延迟、三种失效的区分、Webhook 评估 |
| [security.md](security.md) | 安全与隐私边界、禁止事项、威胁与防护、密钥与日志、数据最小化 |
| [error-codes.md](error-codes.md) | OIDC/OAuth 标准错误、自定义错误码与处理建议 |
| [testing.md](testing.md) | 测试环境接入方法、联调步骤、虚构测试用户规划、联合验收用例 |
| [HANDOFF_PROMPT.md](HANDOFF_PROMPT.md) | 给 O-SIM 开发 Agent 的初始处理提示词（v1） |
| [HANDOFF_PROMPT_V2.md](HANDOFF_PROMPT_V2.md) | 回复 O-SIM 反馈 v1.1、继续第一阶段收口的最新提示词（v2） |
| [FEEDBACK_RESPONSE.md](FEEDBACK_RESPONSE.md) | 对 O-SIM 第一阶段反馈 v1.1 的逐条回复、A2 修订、E2/E3 平台侧答复 |
| [openapi.yaml](openapi.yaml) | OpenAPI 3.1 文档（标准 OIDC 端点 + 自定义状态查询接口） |
| [config.example.env](config.example.env) | 配置模板（全部密钥为占位符） |
| [examples/](examples/) | 虚构 JSON 示例：用户资料、队伍关系、实名状态、禁用账号、错误响应 |

---

## 4. 第一阶段结束后的待确认事项（进入第二阶段前）

1. **生产公网域名与 HTTPS**：确认 `APP_PUBLIC_ORIGIN` 最终值（`issuer` 依赖它），确认反向代理、持久化磁盘和证书。
2. **允许登录 O-SIM 的账号范围**：建议默认允许已启用学生和已启用教练；建议**拒绝 administrator** 登录 O-SIM，避免管理权限混用。试训、非在役（退队/毕业）是否允许认证及允许哪些游戏功能，需 O-SIM 与负责人确认。
3. **正式实名认证**：现有系统没有正式实名认证。第二阶段是仅返回 `real_name_verified=false`，还是新增受控的人工/外部实名核验状态与审计流程，需产品确认。
4. **真实姓名授权策略**：建议默认不申请 `osim:real_name`；仅 O-SIM 实名参赛等场景单独申请并记录用户同意。
5. **昵称/头像**：是否第二阶段在管理系统新增，还是 O-SIM 使用自己的昵称/头像并只读取校队身份。
6. **O-SIM 采用统一后端换码还是原生客户端公共客户端直连换码**：推荐统一后端 + 独立 Client ID/回调路径，详见 `authentication.md`。
7. **OIDC 组件选型**：是否允许引入 npm 依赖并在 Docker/CI 中执行依赖安装；若不允许，确认采用兼容替代方案。
8. **O-SIM 侧配置信息**：正式/测试域名、回调地址、Android 包名与签名指纹、Windows 回调方案、Webhook 接收地址（若启用）、安全联系人。
9. **测试环境域名与凭据交接渠道**：测试账号密码、Client Secret 必须通过负责人认可的安全渠道交接，不写入 Git、文档或聊天记录。

---

## 5. 本次第一阶段实际执行内容

- 只读检查 `src/`、`package.json`、`Dockerfile`、`docker-compose.yml`、`render.yaml`、`.github/workflows/ci.yml`、`spec.md`、`docs/deploy/github-deploy.md`、`docs/testing/` 等文件。
- 核对现有 SQLite 表结构、账号模块、会话实现、角色与成员状态、资料审核与实名能力。
- 未启动或修改任何生产服务，未连接修改数据库，未输出任何真实账号密码、哈希、密钥或隐私数据。
- 仅新增 `osim-integration/` 目录下的设计文档、OpenAPI 与虚构示例；现有已修改文件保持原样。

---

## 6. 需要 O-SIM 团队反向提供的信息清单

以下信息尚未由 O-SIM 团队提供，统一使用待确认占位符，不在本报告中猜测生产地址或凭据：

| 类别 | 需要的信息 | 状态/占位符 |
| --- | --- | --- |
| 产品信息 | 游戏正式中文/英文名称、运营主体、官网域名 | `<OSIM_GAME_NAME>`、`<OSIM_OFFICIAL_SITE>` |
| 网页端 | 正式/测试网页源（Origin）与登录回调地址、注销后跳转地址 | `<OSIM_WEB_ORIGIN>`、`<OSIM_WEB_CALLBACK_URI>`、`<OSIM_WEB_POST_LOGOUT_URI>` |
| 游戏后端 | 正式/测试 API 域名、接收回调/换取游戏会话的服务地址、出口 IP（如有白名单需求） | `<OSIM_API_ORIGIN>`、`<OSIM_SERVER_CALLBACK_URI>` |
| Windows 客户端 | 回调方案（推荐系统浏览器 + O-SIM 服务端 HTTPS 回调 + 自定义协议回传一次性票据，或 loopback/public client）、协议名、票据有效期 | `<WINDOWS_REDIRECT_SOLUTION>`、`<WINDOWS_CALLBACK_URI>` |
| Android 客户端 | 应用包名、Debug/Release 签名证书 SHA-256 指纹、App Links 域名/路径或备选回调 scheme | `<ANDROID_PACKAGE_NAME>`、`<ANDROID_CERT_SHA256_DEBUG>`、`<ANDROID_CERT_SHA256_RELEASE>`、`<ANDROID_CALLBACK_URI>` |
| 客户端接入方式 | 是否采用“统一 O-SIM 后端换码 + 一次性票据”，还是原生 public client 直连；是否需要平台支持 `token_endpoint_auth_method=none` | `<OSIM_TOKEN_EXCHANGE_ARCHITECTURE>` |
| 授权范围 | 实际申请的 scope（默认建议 `openid osim:identity offline_access`；是否申请 `profile`；是否因实名参赛申请 `osim:real_name`）及用途说明 | `<OSIM_REQUESTED_SCOPES>`、`<OSIM_REAL_NAME_USE_CASE>` |
| 账号规则 | 已有独立游戏账号与新校队账号的绑定/冲突/解绑交互；同一用户多端登录策略；游戏自身会话有效期；退队/毕业后保留哪些游戏数据与权限 | `<OSIM_ACCOUNT_LINKING_POLICY>`、`<OSIM_GAME_SESSION_POLICY>` |
| 同步与通知 | 是否需要 Webhook、接收地址、接收端 TLS 与验签能力；可接受的缓存/刷新周期与最大生效延迟 | `<OSIM_WEBHOOK_URL>`、`<OSIM_CHANGE_SLA>` |
| 联调与测试 | 测试环境地址、测试负责人/安全联系人、安全凭证接收渠道与方式、测试用户创建需求确认、预计并发/调用量（用于限流评估） | `<OSIM_TEST_CONTACT>`、`<SECURE_CREDENTIAL_CHANNEL>`、`<EXPECTED_QPS>` |
| 上线计划 | 预计开发/联调/上线时间、是否需要灰度、发布回滚联系人 | `<OSIM_TIMELINE>`、`<OSIM_RELEASE_CONTACT>` |

上述信息通过负责人认可的安全渠道提供；Client Secret、测试账号密码和 Webhook 密钥**不得**通过普通文档、Git 仓库或聊天消息明文传递。
