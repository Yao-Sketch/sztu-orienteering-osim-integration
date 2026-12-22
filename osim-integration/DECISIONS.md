# O-SIM 统一账号接入决策 v2

2026-12-22 · O-SIM 侧维护 · 第一阶段协议评审

**接受校队平台对 A2 四项 P0 和四项 P1 的修订方向。** 每个环境采用三个登录客户端和一个状态查询客户端。平台侧下一步请先修正令牌响应模型，再澄清两处测试表述，详见[评审与验收](REVIEW.md)。请在[执行记录](IMPLEMENTATION.md)回填修订提交和验证结果。

本轮依据为 [8dc93b0 版平台回复](https://github.com/Yao-Sketch/sztu-orienteering-osim-integration/blob/8dc93b0c3d9797868fa637741daa7c68fcd4df94/osim-integration/FEEDBACK_RESPONSE.md)。双方可据此准备测试。开发、客户端登记、部署与上线均需相应负责人另行确认。

## 一、A2 逐项确认

| 项目 | 结论 | 双方采用的约定 |
| --- | --- | --- |
| P0-1 三端登录 | 接受 | O-SIM 后端生成、保存并消费 `state`、`nonce` 和 PKCE S256 的 `code_verifier`。平台只登记后端 HTTPS 回调。设备凭证独立于平台授权。 |
| P0-2 内省与状态 | 接受 | 原登录客户端只内省本客户端的授权。第 4 个客户端只凭 `client_credentials` 申请 `osim.accounts.read` 并查询状态。账号仍启用时，已撤销的授权也必须返回 `active=false`。 |
| P0-3 身份核对 | 接受 | 预配置的发行者、Discovery 的 `issuer`、ID Token 和 UserInfo 的 `iss` 必须精确一致。UserInfo 的 `sub` 须与 ID Token 和已有绑定一致。失效内省只要求 `active=false`。 |
| P0-4 成员版本 | 接受 | UserInfo 和状态接口共用账号级单调版本 `profile_revision`。每个用户在同一 `(school_id, team_id)` 最多一条当前关系。重复、冲突、缺版或版本倒退时暂停受影响的队伍权益，重查后再决定。 |
| P1-5 回调 | 接受 | 状态客户端没有授权回调或注销返回地址，也无权获取 UserInfo、内省或撤销用户令牌。 |
| P1-6 字段 | 接受 | Discovery 标明版本字段及独立服务范围。授权 `osim:identity` 后按约定必返 `real_name_verified` 和成员的 `school_name`。缺少核验标记时按未证明处理并记录契约异常。 |
| P1-7 接口与错误 | 接受，模型待修 | 三种授权请求分开校验。首次换码须有 ID Token，续期须轮换刷新令牌。接受 GET/POST 注销、撤销成功 200 空体、限流及状态错误约定。生成客户端前先通过 [R1](REVIEW.md#r1)。 |
| P1-8 缓存与时间 | 接受 | Discovery、JWKS 遵循公开缓存头，敏感响应使用 `no-store`。同主体同版本的资料时间一致，检查时间单独记录。 |

## 二、登录、绑定与队伍权益

- 首期三端申请 `openid osim:identity offline_access`。不申请 `profile`、`osim:real_name`。不接收真实姓名、学号、联系方式、考勤、训练或健康数据。使用游戏昵称，队伍审核只证明队伍关系。
- 保留独立账号、校队登录和游客单机。以 `(issuer, sub)` 唯一关联游戏账号。首次登录由玩家选择创建或绑定。已有玩家验证双方账号后主动确认，禁止按姓名、昵称或其他资料自动合并。解绑前须有其他可用登录方式。
- 账号、授权和游戏准入均有效时，按目标队伍关系判断权益。在役成员还须符合相应队伍规则。试训成员仅能凭 O-SIM 有效邀请参加指定训练，不能以试训身份报名队内正式赛事。任何平台角色都不会自动取得游戏管理权或私人轨迹权限。
- 非在役、毕业或退队后，平台仍允许认证者可普通登录。取消相应队伍权益，保留个人进度、装备和历史成绩。管理专用、待审、被拒、停用及注销账号不得通过校队登录。
- 活跃会话每 5 分钟内复核授权和资格。绑定、解绑、报名及进入队伍专属功能前实时内省并查状态。版本变化时重取 UserInfo。普通资料最长 15 分钟刷新，首期不开 Webhook。失联时暂停无法确认的队伍权益，保留独立登录和单机，恢复后复核。
- 退出游戏清理当前游戏会话并撤销对应刷新授权，默认不跳转平台。普通平台退出只影响当前设备关联会话。取消某客户端授权只影响该客户端。改密、重置或停用使全部旧授权失效，重新启用后需重新登录。

## 三、平台回复第 7 节所需信息

每环境分开登记，三端和状态服务均采用机密客户端，认证采用 `client_secret_basic`。O-SIM 后端保管平台密钥、换码和刷新，设备只取得游戏会话。优先评估复用现有香港服务器与域名，测试与生产须隔离。

| 环境 | 网页源 W | 游戏 API 源 G | 平台 issuer | 组织及队伍 ID |
| --- | --- | --- | --- | --- |
| 测试 | 待确认 | 待确认 | 待平台确认 | 待平台确认 |
| 正式 | 待确认 | 待确认 | 待平台确认 | 待平台确认 |

下列仅为路径模板。源地址、域名控制权和证书核实后，双方逐条核准完整 HTTPS 地址。不得将模板、既有内测站或示例值加入白名单。

| 端 | 平台授权回调 | 用户选择退出平台时的返回地址 |
| --- | --- | --- |
| 网页 | `W/auth/sztu/callback` | `W/auth/sztu/signed-out` |
| Windows | `G/auth/sztu/windows/callback` | `G/auth/sztu/windows/signed-out`，按需登记 |
| Android | `G/auth/sztu/android/callback` | `G/auth/sztu/android/signed-out`，按需登记 |
| 状态服务 | 无 | 无 |

- Windows 使用系统浏览器，候选唤起地址 `osim://auth/complete` 注册状态待核实。无法唤起时，浏览器与客户端核对同一确认码，由原设备短轮询配对。
- Android 首选经 `assetlinks.json` 验证的 `W/app/auth/complete`，失败走原设备配对。域名控制权、最终包名及 Debug、Release 签名指纹待发布方核验。RC12 指纹仅供版本核对。
- 设备发起时保留一次性领取凭证，后端保存校验摘要。游戏票据有效期 60 秒，绑定事务、客户端及原设备证明，在 `G/auth/sztu/session/exchange` 通过 POST 一次性领取。唤起、配对和领取地址都不登记为平台回调。
- 限流按[平台回复第 5 节的初值](https://github.com/Yao-Sketch/sztu-orienteering-osim-integration/blob/8dc93b0c3d9797868fa637741daa7c68fcd4df94/osim-integration/FEEDBACK_RESPONSE.md)进入隔离压测。固定出口及白名单需求、压测窗口、双方技术与安全联系人、发布回滚负责人和安全交接渠道均待确认。仅在公开仓库记录核验状态，敏感参数和凭据通过双方批准的渠道交接。
