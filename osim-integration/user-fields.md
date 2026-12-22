# 用户字段说明与映射

> 字段名称以当前数据库与 OIDC 标准为准；表中“现阶段”指**当前代码真实能力**，“第二阶段”指实现 OIDC 对接时的计划新增能力。所有示例均为虚构数据。

## 1. 现有字段映射总表

| 建议字段 | 现阶段真实来源 / 状态 | 第二阶段对外返回 | 分类 | 所需 scope | 说明 |
| --- | --- | --- | --- | --- | --- |
| `sub` | `users.id`（32 位小写十六进制随机值），**已实现且稳定** | UserInfo 顶层 `sub`，所有 Token 的 `sub` | 必要 | `openid` | 永久唯一身份标识；学号/姓名/角色/队伍/密码变化均不变 |
| `user_id` | 同 `users.id` | 与 `sub` 相同的兼容别名字段 | 必要 | `osim:identity`（`sub` 在 `openid`） | 便于按建议字段名读取，必须与 `sub` 完全一致 |
| `username` | `users.login_id`（学生=12 位学号，教练=登录账号），**可被教练修改** | **不返回**（不提供给 O-SIM） | 敏感/不需要 | 无 | 学号可变更且属于个人标识，不属于第一阶段最小必要数据 |
| `nickname` | **不支持**，`users` 无此列 | 若申请 `profile` 返回 `null`（或第二阶段新增字段后返回） | 可选 | `profile` | 当前游戏内昵称可由 O-SIM 自行维护；不得用真实姓名冒充昵称 |
| `avatar_url` | **不支持**，无头像字段/上传能力 | 若申请 `profile` 返回 `null`（或后续新增后返回） | 可选 | `profile` | 现阶段上传文件仅支持 PDF，不是头像 |
| `real_name` | `users.name`，用户注册/申请时自行填写，教练可审核/修改 | 仅在授予 `osim:real_name` 时返回 `real_name` | 敏感 | `osim:real_name` | 当前仅代表自行填写 + 队伍审核，不等于正式实名认证；默认不返回 |
| `real_name_verified` | **当前不存在正式实名认证**，无字段 | `osim:identity` 下必返布尔值；当前真实用户为 `false`（除非后续完成正式核验）；缺失按未证明/否处理 | 必要（资格判断）/但需按策略 | `osim:identity` | 不能把教练注册审核直接置为 `true` |
| `verification_type` | 当前无实名认证模型；可区分“自行填写”和“教练审核注册/资料”的流程 | `none` / `team_review` / `formal_real_name`（拟新增） | 敏感（与实名相关） | `osim:real_name` | `team_review` 明确表示队伍身份审核，不等于实名认证；未授权时省略 |
| `verified_at` | 当前无该字段；审核时间仅可从 `updated_at`/审计日志间接获取且不可靠 | 拟新增记录审核/认证完成时间，未知为 `null` | 敏感 | `osim:real_name` | 队伍审核时间或正式认证时间需区分来源，ISO 8601 UTC；未授权时省略 |
| `iss` | 平台 `issuer` 配置（第二阶段） | UserInfo 返回，与 Discovery `issuer` 精确一致 | 必要（发行者校验） | `osim:identity` | O-SIM 校验 ID Token 与 UserInfo 的 `iss`；`sub` 必须与 ID Token/已关联身份一致 |
| `profile_revision` | 第二阶段新增账号级版本 | UserInfo 与状态接口返回同一单调整数 | 必要（变更检测） | `osim:identity`（状态接口使用服务凭证） | 资料/账号/角色/成员/实名变化递增，普通登录不递增；无逐成员版本 |
| `school_id` | **无学校表**；当前隐含深圳技术大学 | 配置化 `ORG_SCHOOL_ID`；每个 membership 内返回 | 必要（多组织识别） | `osim:identity` | 需负责人确认稳定标识，如 `sztu`；未来支持多学校 |
| `school_name` | 前端品牌为深圳技术大学，但无数据库字段 | 配置化 `ORG_SCHOOL_NAME`；每条 membership 必返字符串 | 必要 | `osim:identity` | 示例值“深圳技术大学”，实际以配置为准 |
| `team_id` | **无队伍表**；当前只有单支定向越野队 | 配置化 `ORG_TEAM_ID`；每个 membership 内返回 | 必要 | `osim:identity` | 未来多队伍时作为稳定键 |
| `team_name` | 无队伍字段（页面标题/说明体现） | 配置化 `ORG_TEAM_NAME`；每个 membership 内返回 | 必要 | `osim:identity` | 示例值“深圳技术大学定向越野队” |
| `member_id` | 无独立成员表；当前账号即成员 | 单队伍阶段可等于 `users.id`；多队伍阶段为成员关系唯一 ID | 必要 | `osim:identity` | O-SIM 关联游戏账号必须用 `sub`，不要用 `member_id` |
| `member_role` | 学生 `role=student`；教练 `role=coach` + `position`（队长/教练/赛训组） | 映射为 `member`/`team_captain`/`coach`/`training_staff`，每个 membership 内返回 | 必要 | `osim:identity` | 管理员默认不参与 O-SIM 登录 |
| `member_status` | 学生 `users.member_status`：`active`（在役）、`inactive`（非在役/退队/毕业）、`trial`（试训）、`invalid`（停用/拒绝）；教练无该字段 | 学生映射原值；教练在启用状态下返回 `active`；每个 membership 内返回 | 必要 | `osim:identity` | 退队/毕业为 `inactive`，不等于账号停用 |
| `account_status` | `users.account_status`：`pending`/`enabled`/`disabled`/`rejected` | 原值映射；预留 `deactivated`（注销，当前不支持） | 必要 | `osim:identity` | 持有有效 Token 时通常为 `enabled`；状态查询 API 可见其他状态 |
| `updated_at` | `users.updated_at` **不可靠**：登录创建 Session 时也会刷新 | 第二阶段改为独立的资料/身份变更时间（Unix 秒） | 可选/必要（变更检测） | `osim:identity` | 另计划提供 `profile_revision` 用于增量校验 |
| `joined_on` | `users.joined_on`（仅学生） | 每个 membership 内返回 `YYYY-MM-DD` 或 `null` | 可选 | `osim:identity` | 现有字段，是否开放需确认；对队伍识别可提供 |
| `ended_on` | `users.tenure_stop_on`（仅学生，非在役时多为停止计算队龄时间） | 每个 membership 内返回 `YYYY-MM-DD` 或 `null` | 可选 | `osim:identity` | 表示离队/毕业/停止队龄日期，不等同账号停用时间 |
| `contact` | `users.contact` 手机/联系方式 | **不返回** | 敏感隐私 | 无 | 第一阶段不获取 |
| `grade` | `users.grade`（如 2024级） | **不返回**（第一阶段不需要） | 可选/隐私，不开放 | 无 | 如游戏确有需要另行评审 |
| `sex` | `users.sex` | **不返回**（第一阶段不需要） | 可选/隐私，不开放 | 无 | 涉及个人信息，非必要不开放 |
| `student_number` / `login_id` | `users.login_id`（学生为学号） | **不返回** | 敏感 | 无 | 学号可变更且非必要 |
| 密码哈希 / 密码 | `users.password_hash` | **永不返回** | 严格禁止 | 无 | 不导出、不同步、不提供验证接口给游戏转发密码 |

## 2. 现有能力需要补充的项（第二阶段改造）

1. **资料变更时间/版本**：新增 `profile_updated_at`（ISO 或内部存储）与**账号级** `profile_revision`（单调整数）；避免现有 `users.updated_at` 被登录刷新污染。所有资料修改、成员状态切换、角色/职位变化、账号状态变化、实名状态变更均递增版本；普通登录不递增。UserInfo（`osim:identity`）与状态接口返回同一版本；无逐成员版本字段，同一用户每个 `(school_id, team_id)` 最多一条当前成员关系。
2. **实名/队伍审核模型**：
   - 新增 `identity_verifications` 记录表，支持 `team_review`、`formal_real_name`、`none` 等层级及撤销；
   - 现阶段注册审核/资料审核可视为 `team_review`，但需在第二阶段明确记录审核完成时间与审核来源，不能直接当作 `formal_real_name`；
   - 正式实名认证（若产品确认需要）需另行设计受控核验流程与数据最小化方案，**不保存身份证号、证件照片、人脸、住址、健康信息**，只保存核验状态、方式、来源、时间与审计引用。
3. **昵称/头像（可选）**：仅在 O-SIM 明确需要且负责人确认后新增字段与安全上传；否则接口返回 `null`。
4. **组织/队伍**：
   - 第二阶段用 `app_settings` 配置单学校单队伍，契约固定返回 `memberships` 数组；
   - 未来新增 `schools`、`teams`、`team_memberships`，支持多学校/俱乐部/队伍。
5. **账号注销**：当前没有自助注销；`account_status` 预留 `deactivated`。如果未来支持注销，需定义与 `member_status=inactive`、`disabled` 的区别及对 O-SIM 的通知，不能自动删除 O-SIM 存档。

## 3. 多队伍返回结构

无论当前是否只有一个队伍，`memberships` 始终为数组：

```json
{
  "iss": "https://<PLATFORM_PUBLIC_ORIGIN>",
  "sub": "0123456789abcdef0123456789abcdef",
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

多队伍时同一 `sub` 可能返回多条 membership；O-SIM 需：

- 用 `(issuer, sub)` 找到一个游戏账号；
- 按 `team_id` 分别判断该用户在各队伍中的身份/角色/状态；
- **同一 `(school_id, team_id)` 正常情况下最多一条当前记录**；若收到重复/冲突记录，不得按数组顺序、登录时间或其他队伍状态取“最新”，应暂停该队伍权益并重新获取最新 UserInfo/状态接口；
- 不得因为一条 membership 为 `inactive` 就删除游戏账号或其他队伍的权益；
- 若 `profile_revision` 缺失或倒退，或冲突/成员变化发生在关键操作前，重新获取最新 UserInfo/状态后再决定，不按旧缓存提权。

## 4. `member_role` 映射

| 平台账号 | 数据库字段 | 对外 `member_role` | 说明 |
| --- | --- | --- | --- |
| 学生 | `role=student` | `member` | 试训/非在役由 `member_status` 区分；当前没有“学生队长”字段 |
| 教练职位“队长” | `role=coach`, `position='队长'` | `team_captain` | 属于教练端职位，不是学生干部角色 |
| 教练职位“教练” | `role=coach`, `position='教练'` | `coach` | 与队长/赛训组业务权限相同，但输出原职位 |
| 教练职位“赛训组” | `role=coach`, `position='赛训组'` | `training_staff` |  |
| 管理员 | `role=administrator` | **不返回 / 拒绝登录 O-SIM** | 管理员身份不自动映射为 O-SIM 管理员或教练 |

## 5. `member_status` 与 `account_status` 组合语义

| 场景 | `account_status` | `member_status`（学生） | O-SIM 处理建议 |
| --- | --- | --- | --- |
| 正常在役队员 | `enabled` | `active` | 允许登录并授予校队成员权益 |
| 试训队员 | `enabled` | `trial` | 允许登录；“试训”是否享有比赛/队伍权益由 O-SIM/负责人确认 |
| 退队/毕业/非在役 | `enabled` | `inactive` | 允许认证/查看关联游戏账号，但取消校队身份权益；不删除存档/成绩/资产 |
| 停用账号（管理员） | `disabled` | `invalid`（原状态存 `member_status_before_disable`） | 认证失败；已有 Token 尽快失效；不删除 O-SIM 存档 |
| 待教练审核注册 | `pending` | 数据库可能暂存 `active`，但账号不可登录 | 拒绝认证，提示等待审核 |
| 注册被拒 | `rejected` | `invalid` | 拒绝认证 |
| 管理员账号 | `enabled` | `NULL` | 不开放 O-SIM 登录 |
| 账号注销（未来） | `deactivated`（预留） | — | 认证失败；与在队身份失效区分，不自动删除游戏存档 |

> 注意：现有实现中 `pending` 注册行也会写入 `member_status='active'`，但 `account_status` 阻止其登录；O-SIM 不能只看 `member_status`。

## 6. 字段分级汇总

### 6.1 必要字段（第一阶段 O-SIM 默认 scope：`openid osim:identity offline_access`）

- `iss`（UserInfo 返回，须与 Discovery `issuer` 精确一致）
- `sub` / `user_id`
- `account_status`
- `real_name_verified`（必返布尔；当前真实值为 `false`；缺失按未证明/否处理）
- `profile_revision`（账号级单调版本，与状态接口一致）
- `updated_at`（Unix 秒；与 `profile_revision` 对应的最后变更时间）
- `memberships[].school_id`、`school_name`（`school_name` 必返字符串）
- `memberships[].team_id`、`team_name`
- `memberships[].member_id`
- `memberships[].member_role`
- `memberships[].member_status`

### 6.2 可选字段

- `profile` scope：`nickname`、`avatar_url`（当前均为 `null`，后续可能实现）
- `memberships[].joined_on`、`ended_on`（按实际业务需要；如仅需在队状态可不申请）
- `profile_updated_at` / `profile_revision`（如已包含在 `updated_at` 可视为必要变更检测字段）

### 6.3 敏感字段（默认不返回，单独授权）

- `osim:real_name` scope：`real_name`、`verification_type`、`verified_at`
- 永不向 O-SIM 提供：身份证号、身份证照片、人脸/生物特征、实名原始材料、家庭住址、健康/身体指标、密码、密码哈希、Session Token、手机号 `contact`、学号 `login_id`、成绩/考勤/训练数据。

## 7. 虚构完整 UserInfo 示例

默认 scope（`openid osim:identity offline_access`）响应，虚构用户：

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

> 同主体同版本示例时间：`updated_at=1797926400` 对应 `2026-12-22T08:00:00Z`；状态接口示例的 `profile_updated_at` 与此一致，`checked_at` 仅表示本次检查时间。`nickname`/`avatar_url` 仅在申请 `profile` 时可能返回（当前为 `null`），默认示例省略。

申请 `osim:real_name` 后追加（示例为虚构用户，且仅有队伍审核、未完成正式实名）：

```json
{
  "real_name": "示例队员甲",
  "real_name_verified": false,
  "verification_type": "team_review",
  "verified_at": "2026-09-01T02:00:00Z"
}
```

> 上述 `verified_at` 为第二阶段拟记录字段的示例值；当前数据库无该字段。若尚未记录审核时间则返回 `null`。

更多示例文件见：

- [examples/user-profile.json](examples/user-profile.json)
- [examples/team-membership.json](examples/team-membership.json)
- [examples/identity-verification.json](examples/identity-verification.json)
- [examples/account-disabled.json](examples/account-disabled.json)
