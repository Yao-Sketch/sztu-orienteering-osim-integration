# 对 O-SIM 第一阶段反馈的回复（v1.1）

> 回复对象：O-SIM 开发团队《统一账号第一阶段评审与反向信息清单（v1.1）》  
> 评审基线：公开文档仓库提交 `05432eaddf29b8dc8edaa968406ec1deae5e00b4`  
> 回复日期：2026-12-22  
> 阶段声明：仍为第一阶段接口澄清与文档修订；**未完成第二阶段开发，未创建真实客户端、未修改生产配置、未开放接口或授权上线**。

## 1. 总体结论

- 接受 O-SIM 的四项产品决定：首期不做正式实名、不读取真实姓名/学号/考勤/训练量；在役/试训/非在役按队伍关系和游戏规则处理；保留独立账号、游客单机及故障离线能力；已有玩家验证双方身份后主动绑定。
- **接受 A2 的全部 8 项修订建议**（4 项 P0 + 4 项 P1），并已同步更新本仓库文档：
  - 后端统一创建/保存校队侧 `state`、`nonce`、PKCE `code_verifier`；设备只持一次性领取凭证；深链不作为平台 OAuth 回调登记。
  - 每环境 **3 个登录客户端 + 1 个状态查询服务客户端**；内省只能由签发该授权的原登录客户端进行，服务客户端仅调用账号状态接口。
  - UserInfo 返回 `iss` 并要求与 Discovery 精确一致；O-SIM 校验 UserInfo 的 `sub` 与 ID Token 一致；失效内省只要求 `{"active": false}`。
  - `profile_revision` 为账号级单调版本，UserInfo 与状态接口返回同一版本；同一用户每个 `(school_id, team_id)` 最多一条当前成员关系，冲突时暂停该队权益并重新查询，不按数组顺序取“最新”。
  - 服务客户端无需登记回调/注销地址；仅浏览器授权客户端登记精确回调与注销返回地址。
  - Discovery/OpenAPI 补充 `profile_revision` 与服务专用 `osim.accounts.read` 能力说明；统一 `real_name_verified`、`school_name` 的必填约定和缺失语义。
  - OpenAPI 按三种 grant 拆分请求参数；明确授权码首次交换必须返回 ID Token、刷新必须轮换 Refresh Token；补充 POST 注销、撤销 200 空体兼容、状态 500/503、各端点 429、404 `ACCOUNT_NOT_FOUND`。
  - 分离敏感响应的 `no-store` 与 Discovery/JWKS 的公开缓存；统一同版本示例时间。

## 2. A2 逐条回复

| 编号 | 结论 | 修订落点 |
| --- | --- | --- |
| P0-1 Windows/三端 PKCE 与验证值交接 | **接受**。三端统一由 **O-SIM 后端** 创建并保存校队侧 `state`、`nonce`、`code_verifier`；浏览器只承载授权跳转；设备保存一次性领取凭证，后端通过 `osim://` 或 App Link 仅传 60 秒一次性游戏票据。平台只登记 O-SIM 后端 HTTPS 回调，不登记设备深链；平台端点不变。 | `authentication.md` §5.3–5.5、§7；`security.md` §3.2；`testing.md` §2.2 |
| P0-2 内省与状态接口分工 | **接受**。内省由**原签发该授权的登录客户端**执行；独立的状态查询服务客户端仅使用 `client_credentials`（scope `osim.accounts.read`）调用状态接口，不能内省用户 Token。密码修改/重置、账号停用、撤销授权后，旧授权即使账号仍为 `enabled`，其内省也必须返回 `active=false`；状态接口返回 `enabled` 不代表某个客户端授权仍有效。 | `api-reference.md` §0、§6、§9；`authentication.md` §6.4–6.5、§8.4；`account-sync.md` §3、§5；`testing.md` §2.2、§5 |
| P0-3 `iss` 与 UserInfo/内省 | **接受**。O-SIM 必须以 Discovery 的 `issuer` 精确核对 ID Token 的 `iss`；平台将在 UserInfo 返回 `iss`，O-SIM 校验其与 Discovery 精确一致且 UserInfo 的 `sub` 与关联身份/ID Token 的 `sub` 一致。无效/过期/已撤销 Token 的内省只返回 `{"active": false}`，不要求其他字段。 | `authentication.md` §3.1、§4.2、§6.4；`api-reference.md` §5、§6；`openapi.yaml` UserInfo/IntrospectionResponse；`examples/user-profile.json` |
| P0-4 `profile_revision` 与成员关系唯一性 | **接受**。`profile_revision` 为**账号级**单调整数，所有资料/角色/成员/账号/实名状态变更递增（普通登录不递增）；UserInfo（`osim:identity`）与状态接口返回同一版本。同一用户在同一 `(school_id, team_id)` 最多一条当前成员关系；无逐成员版本。若 O-SIM 收到同一队伍重复/冲突记录，或版本倒退/缺失，暂停该队权益并重新获取最新 UserInfo/状态，不得依据数组顺序、登录时间或其他队伍状态授予权限。 | `user-fields.md` §2–§3、§6；`account-sync.md` §3.2；`api-reference.md` §5、§9；`openapi.yaml` |
| P1-5 服务客户端无回调 | **接受**。仅 3 个浏览器授权客户端登记精确 `redirect_uris` 与 `post_logout_redirect_uris`；状态查询服务客户端两类地址均为空，不参与浏览器授权和 RP 注销。 | `authentication.md` §7；`testing.md` §2.2；`openapi.yaml` |
| P1-6 Discovery/OpenAPI 能力与必填性 | **接受**。Discovery 增加 `profile_revision` 到 `claims_supported`，增加 `osim_service_scopes_supported: ["osim.accounts.read"]`（不向普通用户申请）；`osim:identity` 下 `real_name_verified`、`profile_revision`、`updated_at` 及 membership 的 `school_name` 按必填约定返回；缺失 `real_name_verified` 时按“未证明/否”处理。未授权 `osim:real_name` 时不返回 `real_name`/`verification_type`/`verified_at`，但保留布尔状态。 | `authentication.md` §2.1、§4.2；`user-fields.md` §1、§6；`openapi.yaml` |
| P1-7 接口细节与错误响应 | **接受**。OpenAPI 将 `authorization_code`、`refresh_token`、`client_credentials` 请求体拆分为独立必填结构；授权码首次交换带 `openid` 必须返回 `id_token`；刷新带 `offline_access` 必须返回轮换后的 `refresh_token`。支持 `GET/POST /oauth/session/end`；撤销成功返回 HTTP 200 空体（O-SIM 兼容空体与 JSON）；补齐所有端点 429，状态接口补齐 500/503；自定义 404 使用 `ACCOUNT_NOT_FOUND`；管理员拒绝统一使用 OAuth `access_denied`，不单独使用 `ADMIN_NOT_ALLOWED`。 | `api-reference.md` §4–§9；`error-codes.md` §2–§5；`openapi.yaml` |
| P1-8 缓存与示例时间 | **接受**。Discovery/JWKS 可公开缓存并遵循 `Cache-Control`（建议 1 小时，未知 `kid` 限频刷新）；Token、授权码、UserInfo、内省、撤销、状态、会话结束响应 `Cache-Control: no-store`。统一同主体同版本示例：`profile_revision=7`，`updated_at=1797926400` 对应 `2026-12-22T08:00:00Z`；`checked_at` 仅表示本次检查时间。 | `api-reference.md` §0–§2、§5、§9；`examples/user-profile.json`；示例时间统一 |

## 3. 客户端分工与调用约定（已冻结为第二阶段前提）

每个环境（测试/正式）各自登记 4 个客户端，不跨环境复用：

| 客户端 | 类型 | 认证/授权 | 浏览器回调 | 允许调用 |
| --- | --- | --- | --- | --- |
| O-SIM 网页端 | confidential（网页同源后端） | 授权码 + PKCE S256；`client_secret_basic` | `W{环境}/auth/sztu/callback`（拟议）；注销返回 `W{环境}/auth/sztu/signed-out` | 换码、刷新（仅自己签发的授权）、UserInfo、内省自己的授权、撤销自己的 Token、结束会话 |
| O-SIM Windows 端 | confidential（游戏后端代收） | 同上 | `G{环境}/auth/sztu/windows/callback`（拟议）；需要退出平台会话时 `G{环境}/auth/sztu/windows/signed-out` | 同网页端，由游戏后端调用 |
| O-SIM Android 端 | confidential（游戏后端代收） | 同上 | `G{环境}/auth/sztu/android/callback`（拟议）；需要退出平台会话时 `G{环境}/auth/sztu/android/signed-out` | 同网页端，由游戏后端调用 |
| O-SIM 状态查询服务客户端 | confidential，仅 `client_credentials` | 无用户授权、无 PKCE 用户流程；`client_secret_basic` | **无回调、无注销返回地址** | 仅 `POST /oauth/token`（client_credentials，scope `osim.accounts.read`）与 `GET /api/osim/v1/accounts/{sub}/status`；**不得调用 UserInfo/内省/撤销用户 Token** |

- 三端首期 scope 均为 `openid osim:identity offline_access`；不申请 `profile`、`osim:real_name`。
- Windows/Android 设备深链（`osim://auth/complete`、`W/app/auth/complete`）与 `G{环境}/auth/sztu/session/exchange` 由 O-SIM 自家注册和管理，不登记为平台 OAuth 回调。
- 测试环境回调与正式环境分别登记；完整 URI 待 O-SIM 确认 W/G 后提供。
- 已记录 O-SIM 提供的 RC12 安装包签名指纹仅作版本核对；平台不校验证书指纹，Android 正式信任由 O-SIM 的 `assetlinks.json` 与 Release 签名流程负责；仍待 O-SIM 提供 Debug/Release 指纹。

## 4. E2.2 人员、状态与权益（平台侧回答）

对照 O-SIM E1 表，当前平台可表达情况如下：

| O-SIM 规则 | 平台支持情况与返回语义 | 说明/限制 |
| --- | --- | --- |
| `student`/`coach` 已启用且 `active` | **支持**：认证通过；membership 返回 `member_role`（`member`/`team_captain`/`coach`/`training_staff`）与 `member_status=active`；状态接口 `team_access_allowed=true` | 当前单队伍由配置派生一条 membership；角色按 `users.role` + `coach.position` 映射 |
| `trial` 试训 | **支持状态表达**：可认证（账号启用时），membership `member_status=trial`；`team_access_allowed` 当前仅表示存在可用队伍关系，**试训邀请/指定队内训练资格由 O-SIM 按自己的邀请规则判断** | 平台不提供“试训邀请”数据，也不会把 trial 当成正式队员；试训不能报名队内正式赛事由 O-SIM 执行 |
| `inactive`/退队/毕业 | **支持**：`account_status=enabled` 时可认证（允许普通登录），membership `member_status=inactive`，`ended_on` 为停止计算队龄/离队日期（可能为空）；`team_access_allowed=false` | 平台当前允许启用状态的非在役学生登录查看历史；O-SIM 按 E1 只取消队内权益、保留普通功能/存档。若后续平台停用账号则按 `disabled` 拒绝认证 |
| `invalid`/缺失/冲突 | **支持告警语义**：停用/拒绝账号的 membership `member_status=invalid`，但账号本身拒绝认证；同一队伍重复 membership 属异常，O-SIM 暂停该队权益并重新查询 | 平台第二阶段将加唯一性校验并返回账号级版本，不允许用数组顺序消歧 |
| `administrator`、`pending`、`rejected`、`disabled` | **拒绝校队登录**：授权页返回 `access_denied`；状态接口 `authentication_allowed=false`；不发放授权码/Token | `deactivated` 为预留枚举，当前无自助注销功能；停用不代表删除 O-SIM 档案 |
| 正式实名/真实姓名/学号 | **首期不返回**：当前无正式实名认证，真实用户 `real_name_verified=false`；默认不返回 `real_name`、`verification_type`、`verified_at`、学号 `login_id`、联系方式 | 仅当用户明确授予 `osim:real_name` 且产品后续启用受控核验时才可能返回；当前首期无此需求，T1 的正式实名仅作隔离测试夹具 |
| 昵称/头像 | 平台不提供（无字段/无上传能力）；`profile` scope 下返回 `null` | 首期不申请 `profile`；游戏使用自有昵称/头像 |
| 组织与队伍 ID | 单队伍配置派生数组；`school_id`/`team_id` 建议值待负责人确认后冻结（文档示例为 `sztu`、`sztu-orienteering`，**不视为已确认生产值**） | 多队伍表不在第二阶段最小实现，接口已按数组兼容 |
| 变更生效 | 密码修改/重置/停用/取消授权：旧授权内省/刷新立即失效；成员/角色/资料变化：下一次刷新/UserInfo/状态查询反映（最长 15 分钟），关键操作前重新校验 | 与 O-SIM 建议的活跃会话 5 分钟内复核、关键操作实时复核兼容；Webhook 首期不启用 |

**结论**：首期可以在不申请真实姓名、学号、联系方式的前提下返回队伍身份、账号状态、角色与成员状态；E1 的权益规则平台侧无结构性冲突。平台不提供试训邀请、战绩、健康等业务数据。

## 5. E2.3 环境、容量与限流

- **测试环境**：平台当前尚无隔离的 OIDC HTTPS 测试实例，也没有 OIDC 端点；需要第二阶段获得负责人授权后，在独立域名/独立 `APP_DATA_DIR`/独立 SQLite/独立签名材料与 4 个测试客户端上部署。测试库只创建 `testing.md` 的虚构用户（T1–T9），不复制生产数据。O-SIM 提议优先复用现有香港服务器与域名，平台侧不反对，但具体域名、端口、TLS、回调白名单、容量与隔离条件仍需双方负责人确认，不能视为已确定。
- **限流口径修订**（已更新到 `api-reference.md`，仍为初始建议值、待联合压测确认）：
  - 不以校园共享出口 IP 做低阈值“一刀切”：登录失败保护以 `(login_id + IP)` 计失败次数（5 次/15 分钟退避），IP 维度只设高上限；O-SIM 服务端固定出口 IP 可在测试阶段登记白名单。
  - Token 端点按客户端限流并提高初始上限（建议 600 次/分钟/客户端），足以容纳 100 人在一分钟内从同一后端登录；状态/内省/UserInfo 初始建议 600 次/分钟/客户端，状态接口另按 `sub` 60 次/分钟；具体数值以测试环境压测和 O-SIM 实际出口为准。
  - 接受 O-SIM 对 100 人在线、5 房、单房 20 人、每 5 分钟复核与开赛突发 20 人/10 秒的容量假设，将纳入第二阶段限流与压测基线；当前未做压测承诺。
  - 建议 O-SIM 提前登录、错峰刷新、合并同一授权并发查询；平台在测试环境验证 429 + `Retry-After` 恢复。
- **测试用户**：接受 T1–T9 虚构夹具规划；T3b 两个样本已分配不同 `sub`（`...0004` 与 `...000b`）；测试凭据经由安全渠道交接，当前阶段不提供密码或密钥。
- **可联调时间**：依赖负责人对第二阶段开发、依赖组件引入（OIDC Provider + SQLite adapter + Docker/CI 依赖安装）、隔离环境与安全凭据渠道的授权；当前不能给出已承诺日期。

## 6. E3 仍需负责人落实的事项（平台侧状态）

1. **引入 OIDC Provider 库与构建改造**：技术上建议采用成熟 OIDC Provider 库 + SQLite adapter + 依赖锁文件，并相应修改 Docker/CI；**需负责人批准后才能实施**，当前未改 `package.json`/Dockerfile/生产环境。
2. **账号状态与授权撤销联动**：第二阶段实现密码修改、管理员重置密码、账号停用撤销全部 OIDC Grant/Refresh Token；用户取消某客户端授权仅影响该客户端；该行为与 OIDC 内省 `active=false` 约定一致。
3. **队伍审核与正式实名**：确认当前真实用户一律 `real_name_verified=false`；队伍审核 `team_review` 不等同实名；正式实名仅使用虚构夹具并在未来单独评审。
4. **多队伍、Webhook、账号注销**：多队伍按后续表结构演进，当前配置化单队数组；Webhook 首期不启用；账号注销当前不支持，使用停用、撤销授权和人工处置，不自动删除 O-SIM 存档；教练物理删除时撤销相关授权且 `sub` 永不复用。
5. **普通平台退出范围**：采纳“普通平台退出只影响当前设备的会话/授权”的方向；密码修改、重置、停用才撤销该用户全部授权；全部设备退出另行设计。具体实现随第二阶段会话模型确认并写入测试。

## 7. 下一步需要的输入

请 O-SIM 在确认本回复后提供/确认：

- 测试与正式环境的完整网页 Origin（W）、游戏 API Origin（G），以及每条回调/注销返回完整 HTTPS URI；
- Windows `osim://auth/complete` 注册状态或备选配对事务方案、票据领取细节；Android App Links 域名/路径控制权确认、Debug/Release 证书指纹；
- 游戏后端固定出口 IP（如需平台白名单）与状态查询/登录容量压测窗口；
- 双方技术/安全/发布负责人及安全凭据交接渠道；
- 是否接受本回复中的客户端分权、内省归属、`profile_revision` 与限流口径。

双方确认后，再进入第二阶段实现、部署隔离测试环境与三端联调；正式环境接入仍需负责人明确授权。
