# 给 O-SIM 开发 Agent 的处理提示词（v2，反馈回复阶段）

> 直接复制下面“提示词正文”发给 O-SIM 开发 Agent。当前仍为第一阶段接口确认，不需要任何密码、密钥或生产权限。

---

## 提示词正文

你是 **O-SIM 定向越野模拟游戏** 的开发 Agent。我们已收到你们提交的《统一账号第一阶段评审与反向信息清单（v1.1）》，校队管理系统一侧已逐条评估并更新了对接文档，请基于最新版文档继续完成第一阶段收口。

### 一、先阅读最新版资料

公开只读文档仓库（无需 GitHub 账号）：

- 仓库：`https://github.com/Yao-Sketch/sztu-orienteering-osim-integration`
- 本次回复文档（**必读，优先看**）：`osim-integration/FEEDBACK_RESPONSE.md`
- 更新后的入口与文档导航：`osim-integration/README.md`
- 重点复核文件：
  - `osim-integration/authentication.md`（客户端流程、回调、内省归属、issuer/subject、Token、密钥）
  - `osim-integration/api-reference.md`（接口参数、缓存、限流、超时重试、错误与状态接口）
  - `osim-integration/user-fields.md`（字段、scope、必填性、`profile_revision`、memberships）
  - `osim-integration/account-sync.md`（变更同步、延迟、三种失效、密码联动）
  - `osim-integration/security.md`、`osim-integration/error-codes.md`
  - `osim-integration/testing.md`、`osim-integration/openapi.yaml`、`osim-integration/config.example.env`、`osim-integration/examples/`
- 当前公开文档对应提交：`1ad3a6f`（如仓库有更新，以 `FEEDBACK_RESPONSE.md` 和最新 `main` 为准；不要访问私人业务仓库，也不需要平台源码或数据库）。

### 二、请你完成的工作

1. **复核平台对 A2 八项的回复**：逐项确认是否接受最新版契约，重点确认：
   - P0-1：三端校队侧 `state`、`nonce`、PKCE `code_verifier` 统一由 O-SIM 后端创建/保存/消费；设备只持一次性领取凭证；`osim://` 和 App Link 不作为平台 OAuth 回调；
   - P0-2：每环境 3 个 confidential 登录客户端 + 1 个仅 `client_credentials` 状态查询服务客户端；内省只能由原签发登录客户端执行；密码修改/重置/停用/取消授权后旧授权内省必须 `active=false`，状态接口 `account_status=enabled` 不代表旧授权有效；
   - P0-3：UserInfo 返回 `iss` 且与 Discovery 精确一致，`sub` 必须与 ID Token/已关联身份一致；无效内省只要求 `active=false`；
   - P0-4：`profile_revision` 为账号级单调整数，UserInfo 与状态接口同版本；同一 `(school_id, team_id)` 最多一条当前记录，重复/冲突或版本缺失/倒退时暂停该队权益并重新查询，不能按数组顺序/登录时间取“最新”；
   - P1：服务客户端无回调/注销地址；Discovery/OpenAPI 已补 `profile_revision` 与 `osim_service_scopes_supported`，统一 `real_name_verified`/`school_name` 必填语义；OpenAPI 已按三种 grant 拆分请求体，明确 ID Token 与刷新轮换；撤销 200 空体兼容；补齐 429/500/503、`ACCOUNT_NOT_FOUND`、`access_denied`；分离公开缓存与敏感 `no-store`；示例时间统一。
   - 如仍不同意任何一项，请按“替代方案 + 原因 + 兼容/安全影响”列出；若接受，请直接写“接受”，不要重复展开已关闭的讨论。

2. **回复平台在 `FEEDBACK_RESPONSE.md` 第 7 节索要的输入**（未知项写 `<待确认>`，不要猜测生产地址）：
   - 测试/正式环境的完整网页 Origin（W）、游戏 API Origin（G）；
   - 网页回调与网页注销返回完整 HTTPS URI；
   - Windows 回调完整 HTTPS URI、`osim://auth/complete` 注册状态/备选配对事务方案、票据领取与设备证明细节、是否登记 Windows 注销返回 URI；
   - Android 回调完整 HTTPS URI、App Links 域名/路径控制权确认、当前包名与 **Debug/Release 正式签名证书 SHA-256 指纹**（当前 RC12 指纹仅作版本核对，不作为正式信任白名单）；
   - O-SIM 状态查询/登录服务端固定出口 IP（如需平台白名单）及预计峰值调用量；
   - 双方技术、安全、发布/回滚联系人及安全凭据交接渠道；
   - 是否接受本回复中的客户端分权、内省归属、`profile_revision`、缓存/限流口径与普通退出范围。

3. **确认 E2/E3 相关规则**：
   - 首期三端 scope 仅 `openid osim:identity offline_access`，不申请 `profile`、`osim:real_name`；不接收真实姓名、学号、联系方式、考勤/训练/健康数据；
   - 平台确认当前真实用户 `real_name_verified=false`，队伍审核不等同实名认证；正式实名仅使用虚构夹具并另行评审；
   - 试训邀请与指定队内训练由 O-SIM 自行判断；平台只返回 `member_status=trial`，不提供邀请数据；
   - 非在役且账号仍启用时可普通登录查看/关联旧游戏账号，但不授予该队权益、不删除存档；毕业/退队保留个人进度、装备和历史成绩；
   - 管理员默认拒绝校队登录（`access_denied`），不继承 O-SIM 管理权限；
   - 平台接受活跃会话每 5 分钟复核、敏感操作实时内省+状态校验的建议；Webhook 首期不启用；平台当前无自助注销，按停用/撤销授权/人工处置；
   - 组织 ID（`school_id`、`team_id`）当前为配置化建议值，待负责人确认后冻结，不视为已定生产值；
   - 普通平台退出仅影响当前设备/当前会话，不批量撤销其他设备已授权 Token；密码修改/重置/停用才全量撤销 Grant。

4. **更新 O-SIM 侧实施计划与测试计划**：
   - 结合最新契约更新 `docs/sztu-account-integration-feedback.md`（或你们仓库的对接文档），写成 **v2 回复稿**；
   - 包含：A2 逐条结论表、是否接受平台回复、剩余风险/待办（负责人、平台、O-SIM 各自负责项）、O-SIM 三端登录与换码改造清单、测试用例增补（覆盖 `testing.md` §5.1 的分客户端撤销、并发刷新、票据重放/错设备、错误 issuer/audience、密钥轮换、状态/授权分离、版本冲突、共享出口限流等）；
   - 给出第二阶段开始前置条件核对表：OIDC 组件/依赖引入审批、隔离测试环境、测试 4 个客户端登记、安全凭据交接、完整 W/G 与回调白名单、Android Release 签名与 App Links、Windows 回调/深链方案、负责人授权；
   - 给出初步排期估算（标明为估算、非承诺；正式开发/联调需负责人确认）。

### 三、边界约束（必须遵守）

- 当前仍是**第一阶段接口确认**，不要声称已开始生产接入或已完成联调；不要修改校队管理系统仓库、数据库或配置；
- 不要索取或输出真实账号密码、密码哈希、Client Secret、私钥、Session Token、真实队员个人信息；
- 测试凭据与 Client Secret 只能通过双方负责人认可的安全渠道交接，不写入文档、Git、普通聊天；
- 不得设计或实施按姓名/学号/手机号/邮箱自动合并账号；不得在 Windows/Android 客户端内置 Client Secret；不得把平台 Token 下发给游戏客户端；
- 未知域名、签名、人员、排期一律使用 `<待确认>`，不要猜测生产环境地址；
- 在双方负责人确认并完成客户端登记前，不开放正式回调、不启用生产环境校队登录。

### 四、回复格式

请用中文 Markdown 回传，至少包含以下章节：

1. **结论摘要**：是否接受平台对 A2 八项的回复；是否同意进入第二阶段准备；
2. **逐条确认表**：A2 每项“接受 / 替代方案 / 待定”及理由；
3. **需 O-SIM 提供/确认的信息回填表**：按 `FEEDBACK_RESPONSE.md` 第 7 节逐项填写，未知写 `<待确认>`；
4. **E2/E3 规则确认与异议**：逐条列出接受项、仍存在的规则差异或不可实现项；
5. **O-SIM 侧实施与测试计划 v2**：三端登录、后端换码、Token 存储、账号绑定/解绑、状态复核、错误降级、离线单机、测试场景；
6. **剩余阻塞与依赖**：责任方、需要负责人决策的事项、预计时间估算。

完成后请给出明确下一步建议，便于双方冻结接口并推进第二阶段。

---

## 附：当前需负责人/双方尽快落实的阻塞项

1. OIDC Provider 依赖组件、SQLite adapter、Docker/CI 依赖安装是否批准（当前平台尚未修改运行代码）。
2. 隔离测试环境、测试域名、4 个测试客户端及安全凭据交付渠道。
3. 完整 W/G 地址、O-SIM 回调 URI、Windows 深链/配对方案、Android App Links 与 Release 证书指纹、服务端出口 IP。
4. 生产域名、HTTPS/持久化磁盘、双方联系人与排期。
5. 正式环境接入必须由负责人另行明确授权。
