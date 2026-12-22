# 给 O-SIM 开发 Agent 的处理提示词

> 直接复制下面“提示词正文”交给 O-SIM 开发 Agent 即可。请通过安全渠道另行提供测试凭据，不要写进本仓库或聊天记录。

---

## 提示词正文

你是 **O-SIM 定向越野模拟游戏** 的开发 Agent，负责 O-SIM 客户端与游戏服务器一侧。我们现在处于**统一账号对接第一阶段（接口评审与信息确认）**，尚未进入生产联调。

校队管理系统一侧的第一阶段技术调研报告、能力清单、接口设计草案和 OpenAPI 文档已经整理在**公开只读文档仓库**（无需 GitHub 账号即可打开）：

- 公开文档仓库：`https://github.com/Yao-Sketch/sztu-orienteering-osim-integration`
- 资料目录：`osim-integration/`
- 入口文件：`https://github.com/Yao-Sketch/sztu-orienteering-osim-integration/blob/main/osim-integration/README.md`
- 提示词（本文件）：`https://github.com/Yao-Sketch/sztu-orienteering-osim-integration/blob/main/osim-integration/HANDOFF_PROMPT.md`
- 注意：校队管理系统业务代码仓库是私人仓库，不对外公开，也不需要你访问；所有对接资料以公开文档仓库为准。

### 请你完成的工作

1. **完整阅读资料包**，至少包括：
   - `README.md`：现有系统真实能力、推荐方案、待确认事项、需要 O-SIM 反向提供的信息清单；
   - `architecture.md`：现有架构、目标架构、第二阶段改造项、多队伍演进；
   - `authentication.md`：OIDC 方案、登录时序图、客户端流程、issuer/subject、Token 策略、PKCE、回调注册、密钥管理；
   - `user-fields.md`：字段映射、scope 与字段分级、多队伍结构；
   - `api-reference.md`、`error-codes.md`、`openapi.yaml`：接口契约与错误码；
   - `account-sync.md`、`security.md`、`testing.md`、`config.example.env`、`examples/`。

2. **输出一份书面评审与对接计划回复**（建议保存为 O-SIM 仓库中的 `docs/sztu-account-integration-feedback.md`，并同步给校队管理系统一侧），必须包含以下章节：

   - **A. 结论与确认项**：逐项确认是否接受以下契约；如有修改意见请按文档章节编号列出，并说明理由与兼容影响：
     - OIDC Authorization Code + PKCE S256；
     - `issuer = https://<PLATFORM_PUBLIC_ORIGIN>`，`sub = users.id`（32 位小写十六进制，跨端一致、永久稳定）；
     - 默认 scope：`openid osim:identity offline_access`；`profile` 可选（当前昵称/头像为 `null`）；`osim:real_name` 为敏感 scope，默认不申请，仅在实名参赛等必要场景单独申请并经用户明确同意；
     - `memberships` 数组结构（school/team/member_id/member_role/member_status/joined_on/ended_on）；
     - Token 有效期与刷新轮换策略（授权码 5 分钟一次性、Access Token 15 分钟、ID Token 10 分钟、Refresh Token 30 天且每次刷新轮换、旧 Refresh Token 重放触发授权撤销）；
     - 账号状态查询接口 `GET /api/osim/v1/accounts/{sub}/status` 及错误码；
     - 管理员账号默认拒绝登录 O-SIM、退队/毕业不删除 O-SIM 存档、平台不可用不影响离线单机。
   - **B. 需要 O-SIM 提供的信息（逐项填写，未知写“待确认”，不要猜测生产地址）**：
     - 游戏正式名称（中/英文）、运营主体、官网域名；
     - 正式与测试环境的网页端 Origin、游戏后端 API 域名；
     - 网页端回调地址、注销后跳转地址（分环境）；
     - Windows 客户端回调方案（系统浏览器 + 服务端 HTTPS 回调 + 自定义协议回传一次性票据，或 loopback/public client），协议名、回调地址、票据有效期；
     - Android 应用包名、Debug/Release 签名证书 SHA-256 指纹、App Links 域名/路径或备选方案；
     - 客户端换码架构：是否统一由 O-SIM 后端换码并下发一次性票据，还是原生 public client 直连（若需 `token_endpoint_auth_method=none` 请说明）；
     - 需要申请的客户端数量与类型（网页/Windows/Android/服务端）、各自 Client 类型与 scope；
     - 是否申请 `profile`、是否申请 `osim:real_name` 及具体业务用途；
     - 独立游戏账号与校队账号绑定/冲突/解绑规则，`(issuer, sub)` 唯一关联方案；
     - 游戏自身会话有效期、多端并发策略、退队/毕业后保留的存档与功能范围；
     - 是否需要 Webhook 实时变更通知、接收 URL、验签能力；可接受的刷新/状态校验周期；
     - 预计调用量与并发、测试与上线时间、技术与安全联系人；
     - 安全凭据接收渠道（不通过普通文档、Git、聊天传递 Client Secret、测试账号密码或 Webhook 密钥）。
   - **C. O-SIM 侧实现方案**：说明客户端登录流程（网页/Windows/Android 系统浏览器）、游戏后端换码与 Token 存储（加密、不落客户端/日志）、ID Token 验签与 JWKS 缓存、Refresh Token 轮换处理、`(issuer, sub)` → 游戏账号唯一映射、资料版本/状态校验、关键操作前重新校验、注销/撤销、错误码处理、平台不可用时离线单机降级、存档保留策略。
   - **D. 测试与联调需求**：你需要的测试用户类型（可对照 `testing.md` 的 T1–T6，并补充场景）、客户端回调白名单、测试环境地址/域名、验收用例补充。说明你将在何时需要真实测试 Client ID（凭据由安全渠道交接）。
   - **E. 风险、阻塞与待决策问题**：列出所有需要校队管理系统负责人或双方共同确认的问题；对于资料中标注“当前不支持/第二阶段新增”的能力（正式实名认证、昵称头像、多队伍表、Webhook、账号注销等），请明确你的依赖程度与可接受的过渡方案。

3. **边界约束（必须遵守）**：
   - 当前阶段只做评审、信息确认和方案设计，不要要求或尝试连接校队管理系统数据库，不要索取密码哈希、明文密码、真实队员数据、Session Token 或管理员权限；
   - 不得设计/实现按姓名、学号、手机号、邮箱自动合并账号的逻辑；不得在 Windows/Android 客户端内置 Client Secret 或平台长期密钥；
   - 不得猜测生产域名与回调地址；所有未知项使用 `<待确认>` 占位符；
   - 不得在回复、代码或文档中写真实测试账号密码、Client Secret、私钥或真实队员信息；
   - 不要修改校队管理系统仓库；你的交付物放在 O-SIM 自己的仓库/文档中，并回传评审结论；
   - 在双方确认接口规范并收到测试环境 Client ID 与安全交接的测试凭据前，不进入生产联调，不开放生产回调地址。

4. **回复格式要求**：使用中文 Markdown，按 A–E 分节；涉及接口变更意见时引用 `osim-integration/` 中具体文件名与章节；涉及字段/错误码时使用与文档一致的命名。完成后给出明确的下一步建议（例如：待双方确认的接口冻结项、需要平台侧提供的测试环境清单、预计开发排期）。

---

## 附：校队管理系统一侧当前待确认项（供 O-SIM 评审时关注）

1. 正式公网域名、HTTPS 与 `issuer`（仓库未固化生产域名）。
2. 允许登录 O-SIM 的账号范围：学生、教练、试训、非在役、管理员（当前建议：启用学生与启用教练可登录；管理员默认拒绝；试训/非在役的游戏权益范围待确认）。
3. 正式实名认证模型：当前系统没有正式实名认证，只有队伍身份审核（`real_name_verified=false`）；是否新增受控实名核验流程待负责人确认。
4. 真实姓名授权策略：默认不申请 `osim:real_name`。
5. 是否允许引入 OIDC Provider 依赖并更新 Docker/CI。
6. 测试环境部署、测试 Client 注册与安全凭据交接渠道。
