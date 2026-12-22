# 现有架构与目标架构

## 1. 现有技术架构（基于代码核实）

### 1.1 技术栈

| 层次 | 实际情况 | 代码位置 |
| --- | --- | --- |
| 前端 | 原生 HTML + CSS + JavaScript 单页应用；无 React/Vue、无打包构建；由 Node 服务直接静态返回 | `src/public/index.html`、`src/public/app.js`、`src/public/styles.css` |
| 后端 | Node.js ≥ 22.5（Docker/CI 使用 Node 24），ESM；内置 `node:http` 创建服务；无 Web 框架 | `src/server.js`、`src/app.js` |
| 数据库 | 内置 `node:sqlite` 的 `DatabaseSync`，SQLite 单文件 WAL，`PRAGMA foreign_keys = ON`；启动时自动执行 `SCHEMA` 与增量迁移 | `src/db.js` |
| 测试 | 内置 `node:test`，`npm test`；CI 同时执行语法检查与发布前检查 | `tests/`、`ops/testing/seed-test-data.mjs` |
| 依赖 | `package.json` 无 `dependencies`/`devDependencies`，无 `node_modules` 需求 | `package.json` |
| 安全基础 | scrypt 密码哈希、SHA-256 Session Token、SameSite Cookie、同源 Origin 校验、基础安全响应头 | `src/shared/security.js`、`src/app.js` |

### 1.2 后端 API 与路由

- 前后端同源部署，API 前缀 `/api/`，JSON 请求与响应，统一响应头 `Cache-Control: no-store`。
- 错误格式为 `{ "error": "中文提示", "code": "错误码", "details": 可选 }`，由 `AppError` 统一处理。
- 写操作（POST/PATCH/DELETE）在存在 `Origin` 头时校验 `Origin.host === Host`，否则 403；没有独立 CSRF Token。
- 已存在健康检查 `GET /api/health`（返回 `status`、`timeZone`）。
- 页面入口：`/`、`/honors`、`/leaderboard`、`/training`；静态资源由同一个服务返回。
- 响应安全头：`X-Content-Type-Options: nosniff`、`X-Frame-Options: DENY`、`Referrer-Policy: same-origin`、严格 CSP（`default-src 'self'`，`frame-ancestors 'none'`，`form-action 'self'`）。
- **没有 CORS 配置**，没有全局请求限流，没有登录失败锁定。

### 1.3 部署方式

仓库中存在以下部署资产：

- 本地：`npm start`，默认监听 `127.0.0.1:3000`，数据目录 `APP_DATA_DIR`，附件目录 `APP_UPLOAD_DIR`。
- Dockerfile：`node:24-bookworm-slim`，仅复制 `package.json` 与 `src/`，以 `node src/server.js` 启动，健康检查 `/api/health`。
- Docker Compose：单服务 + 命名卷 `sztu-data:/app/data`。
- Render Blueprint：`render.yaml` 配置 Docker、`/api/health` 健康检查、`/app/data` 1GB 持久化磁盘；平台会提供公网 HTTPS 入口（具体域名由 Render 分配或自定义，仓库未固化）。
- GitHub Actions：语法检查、`npm test`、`ops/release/preflight.mjs`。

**环境变量清单（现有）**：

| 变量 | 作用 | 备注 |
| --- | --- | --- |
| `HOST` / `PORT` | 监听地址与端口 | 容器/云平台需 `HOST=0.0.0.0` |
| `APP_DATA_DIR` | SQLite 数据目录 | 必须挂持久化卷 |
| `APP_UPLOAD_DIR` | PDF 附件目录 | 必须挂持久化卷 |
| `COOKIE_SECURE` | 为 `true` 时 Session Cookie 增加 `Secure` | 公网 HTTPS 必须为 `true` |
| `APP_PUBLIC_ORIGIN` | 平台公网地址，用于生成高驰回调地址 | 反向代理下应显式配置 |
| `APP_INTEGRATION_SECRET` | 手表集成凭证 AES-GCM 加密密钥；未设置时在附件目录生成 `.integration-key` | 不是 OIDC 签名密钥 |
| `COROS_MCP_URL` / `COROS_ISSUER` | 出站高驰 OAuth 配置 | 与统一认证无关 |
| `ADMIN_USERNAME` / `ADMIN_PASSWORD` / `ADMIN_NAME` | 仅 `bootstrap-admin.js` 初始化管理员使用 | 不写入仓库 |

**环境现状**：

- 没有正式的开发环境、测试环境、正式环境三套独立配置/域名定义。
- 本地存在 `data/` 与 `data-manual/` 两个 SQLite 数据目录（均被 `.gitignore` 忽略）；`data-manual` 与 `ops/testing/seed-test-data.mjs` 用于人工测试。
- 测试使用内存 SQLite 或独立测试库；CI 使用临时目录。
- 公网 HTTPS 能力取决于实际部署（Render 或自建反向代理）；仓库中**不能确认当前生产是否已上线及域名**。

### 1.4 现有数据模型（与账号/身份相关）

| 表 | 关键字段 | 说明 |
| --- | --- | --- |
| `users` | `id`、`role`、`login_id`、`password_hash`、`name`、`grade`、`sex`、`contact`、`position`、`account_status`、`member_status`、`member_status_before_disable`、`joined_on`、`tenure_stop_on`、`rejection_code`、`rejection_note`、`created_at`、`updated_at`、`password_changed_at`、`last_login_at`、`created_by` | 账号与队员/教练身份共用一张表；无昵称/头像/实名认证字段 |
| `sessions` | `token_hash`、`user_id`、`expires_at`、`created_at` | 每行一个登录会话；只存 Token 的 SHA-256 |
| `profile_requests` | `id`、`user_id`、`changes_json`、`reason`、`status`、`review_reason`、`reviewed_by`、`reviewed_at`、`created_at` | 学生资料修改申请及教练审核 |
| `member_status_history` | `user_id`、`old_status`、`new_status`、`reason`、`operator_id`、`season_key`、`created_at` 等 | 成员状态变更留痕 |
| `audit_logs` | `category`（`account`/`business`）、`actor_user_id`、`action`、`object_type`、`object_id`、`before_json`、`after_json`、`reason`、`created_at` | 账号与业务审计日志 |
| `app_settings` | `key`、`value` | 运行期配置键值 |

**不存在的表和字段**：学校表、队伍表、多队伍成员表、OAuth/OIDC 客户端表、Token/Grant 表、实名认证记录表、昵称/头像字段、资料版本号字段。

**关键枚举**：

- `users.role`：`student` | `coach` | `administrator`
- `users.position`（教练职位）：`队长` | `教练` | `赛训组`
- `users.account_status`：`pending` | `enabled` | `disabled` | `rejected`
- `users.member_status`：`active` | `inactive` | `trial` | `invalid`（学生）；教练该字段为 `NULL`
- 学生停用时：`account_status=disabled`，`member_status` 置为 `invalid`，原状态保存在 `member_status_before_disable`；重新启用时恢复原状态（若原状态有效），否则置为 `inactive`。
- 注册被拒：`account_status=rejected`、`member_status=invalid`；被拒学生可重新提交注册并复用原账号行。

### 1.5 现有认证实现细节

- 学生注册：`POST /api/auth/register`，字段 `studentId`（12 位数字）、`password`（8–128 字符）、`name`、`sex`（男/女）、`contact`；初始 `account_status=pending`，需教练审核。
- 登录：`POST /api/auth/login`，字段 `loginId`、`password`；学生学号不区分大小写匹配（`COLLATE NOCASE`），但学号限定 12 位数字。
- 登录状态检查顺序：用户不存在/密码错 → 401 `INVALID_CREDENTIALS`；`pending` → 403 `ACCOUNT_PENDING`；`rejected` → 403 `ACCOUNT_REJECTED`；`disabled` → 403 `ACCOUNT_DISABLED`；其他非 `enabled` → 401 `UNAUTHORIZED`。
- 会话创建：`createSession` 生成 32 字节随机 Token（base64url），数据库存 SHA-256，有效期 12 小时，并更新 `last_login_at` 与 `updated_at`。
- 会话校验：`findSessionActor` 联表 `sessions` 与 `users`，要求未过期且 `users.account_status='enabled'`；**不要求 `member_status` 为 active**，因此非在役学生仍可登录查看历史。
- 退出/改密/重置/停用：
  - 退出只删除当前 Session。
  - 修改密码（`POST /api/auth/change-password`）删除该用户全部 Session。
  - 管理员重置学生密码删除该学生全部 Session。
  - 管理员停用账号删除该用户全部 Session。
- Cookie：`sztu_session=<token>; Path=/; HttpOnly; SameSite=Strict; Max-Age=43200`，HTTPS 部署时由 `COOKIE_SECURE=true` 增加 `Secure`。
- 密码修改、重置、注册审核、资料审核、账号启停等均写入审计日志；审计日志中有 `before/after`，但部分记录不含完整快照。
- 已知限制：`users.updated_at` 在创建 Session 登录时也会被刷新，**不能直接作为“资料最后变更时间”**。

### 1.6 现有相关 OAuth 集成（出站）

`src/modules/integrations/coros.js` 是出站 OAuth 客户端：

- 通过高驰 MCP 动态客户端注册获取 `client_id`，`token_endpoint_auth_method=none`；
- 使用 PKCE S256、一次性 state（10 分钟过期）、公网 HTTPS 回调；
- `state`、`code_verifier`、access/refresh token 用 AES-256-GCM 加密存储，密钥来自 `APP_INTEGRATION_SECRET` 或本地文件；
- refresh token 每次刷新轮换并持久化，断开时尽力撤销；
- 仅作为跑步数据同步使用，不参与用户登录。

对本项目的启示：系统已有无依赖 Node 服务上实现 OAuth 客户端的经验，但**作为身份提供方**需要新的模块、存储、密钥与安全控制。

---

## 2. 目标架构（第二阶段建议）

### 2.1 总体结构

```mermaid
flowchart LR
  subgraph Clients[O-SIM 客户端]
    W[网页端]
    D[Windows 客户端]
    A[Android 客户端]
  end
  W -->|系统浏览器/PKCE| AUTH[校队管理系统 OIDC 授权端点]
  D -->|系统浏览器/PKCE| AUTH
  A -->|系统浏览器/PKCE| AUTH
  AUTH --> LOGIN[现有登录页/会话]
  AUTH --> CONSENT[授权确认页]
  LOGIN --> DB[(SQLite)]
  CONSENT --> DB
  OSIM[O-SIM 游戏后端] -->|授权码换 Token/刷新/内省/UserInfo/状态查询| OIDC[OIDC Token/UserInfo/JWKS/状态 API]
  OIDC --> DB
  W --> OSIM
  D --> OSIM
  A --> OSIM
  OSIM --> SESSION[O-SIM 自己的游戏账号与会话]
  OSIM --> OFFLINE[离线单机/独立账号]
```

- O-SIM 客户端只与 O-SIM 后端通信取得游戏会话；IdP Token 推荐由 O-SIM 服务端持有，不下发到游戏客户端。
- 校队管理系统不读取或写入 O-SIM 的游戏存档、成绩、独立账号数据。
- 校队管理系统不可用时，不影响 O-SIM 已登录游戏会话和离线单机功能（O-SIM 需按此设计降级）；只是新的校队账号登录、刷新和资料更新会暂时失败。

### 2.2 推荐实现方式

1. **OIDC Provider 模块**：优先采用成熟 Node 库（例如 `oidc-provider`），挂载到现有 HTTP 服务或同一仓库的独立内部进程；使用 SQLite adapter 存储授权请求、Grant、Session、Token、Interaction 等。
2. **复用现有账号**：授权页登录表单调用现有 `authenticatePassword` 与账号状态检查；会话复用与现有平台登录打通，但需为 OAuth 端点处理 Cookie SameSite（详见 `authentication.md`）。
3. **新增数据表（草案）**：
   - OIDC 客户端：`oauth_clients`（或库 adapter 对应表）：`client_id`、名称、平台类型、`client_secret_hash`、认证方式、允许的精确 `redirect_uris`、允许的 `post_logout_redirect_uris`、允许的 scopes、状态、创建/更新时间。
   - OIDC 运行数据：授权码、Refresh Token 哈希/族、Grant、Session、Interaction、同意记录（多数由 `oidc-provider` adapter 生成；若不使用库则需自行设计）。
   - 身份核验：`identity_verifications`（`id`、`user_id`、`verification_level`、`verification_method`、`source`、`verified_at`、`verified_by`、`revoked_at`、`revoked_by`、`revoke_reason`、`created_at`）；**不存身份证号、证件照、人脸或原始材料**。
   - 资料版本：`users.profile_updated_at` 与/或 `profile_revision`（整数递增），只在资料/成员/角色/状态变化时更新，不在普通登录时更新；兼容保留现有 `updated_at` 行为。
   - 可选：`users.nickname`、`users.avatar_url`（需产品确认后再加；未加前接口返回 `null`）。
   - 组织/队伍：第二阶段最小实现可用 `app_settings` 配置 `org_school_id`、`org_school_name`、`org_team_id`、`org_team_name` 并对外返回 `memberships` 数组；未来多组织时新增 `schools`、`teams`、`team_memberships` 表并迁移派生逻辑。
4. **密钥**：OIDC 签名密钥（RSA/EC 私钥 + JWKS 公钥）不写入仓库，保存在持久化磁盘受限权限文件或密钥管理服务；支持多 `kid` 轮换；Client Secret 仅存哈希，明文只在创建时通过安全渠道交付一次。
5. **登录与同意页**：中文界面，复用现有品牌/安全头/CSP；新增“已授权应用”管理入口供用户查看/撤销对 O-SIM 的授权；管理系统管理员与 O-SIM 管理员权限完全隔离。
6. **失效联动**：密码修改、管理员重置密码、账号停用、成员状态/角色变化、资料修改后，更新资料版本；账号停用/密码修改时撤销该用户全部 OIDC Grant/Refresh Token，并清理/失效平台会话。
7. **限流与审计**：新增登录/授权/Token/UserInfo/状态查询限流；OIDC 关键动作写入现有审计日志或独立安全日志（不记录明文密码、Token、Client Secret）。
8. **测试环境**：独立数据目录、独立域名/端口、独立 Client ID、专用虚构测试用户；不复用生产库或真实队员账号。

### 2.3 部署演进与注意事项

- 当前 Dockerfile 不运行依赖安装；若引入 OIDC 库，需在构建阶段安装依赖并固化锁文件，同时保持 `node:sqlite` 实验性 API 的 Node 版本约束。
- 若把 IdP 拆为独立服务，需解决与主系统共享账号数据与状态同步问题；第一阶段建议同进程内挂载，减少跨服务一致性复杂度。后续规模扩大可拆分为独立认证服务，但必须保持 `issuer` 和 `sub` 稳定。
- SQLite 单文件适合当前校队规模；高并发或跨校部署时可迁移到 PostgreSQL，但需保持接口、subject 和字段契约不变。
- 正式上线必须在 HTTPS 反向代理后运行，`COOKIE_SECURE=true`，`APP_PUBLIC_ORIGIN` 与 `OIDC_ISSUER` 配置为同一正式地址；反向代理需设置 `X-Forwarded-Proto` 且限制可信任来源。

## 3. 多学校/多队伍演进设计

当前系统没有学校/队伍表，只有隐含的“深圳技术大学定向越野队”。为了满足未来扩展，同时不在第一阶段大改现有业务：

- 对外接口从第一天起一律返回 **`memberships` 数组**，即使当前只有一项；O-SIM 不得假设只有单队伍。
- Phase 2 配置化返回示例：
  - `school_id = <ORG_SCHOOL_ID>`（建议稳定短标识，如 `sztu`，待确认）
  - `school_name = <ORG_SCHOOL_NAME>`（建议“深圳技术大学”，待确认）
  - `team_id = <ORG_TEAM_ID>`（建议稳定短标识，如 `sztu-orienteering`，待确认）
  - `team_name = <ORG_TEAM_NAME>`（建议“深圳技术大学定向越野队”，待确认）
- 后续新增 `schools`、`teams`、`team_memberships` 表，将 `users.member_status`、`coach.position` 等现有字段迁移/映射为成员关系；`sub` 仍是账号级 `users.id`，不随队伍变化。
- 如果同一账号加入多个队伍，`memberships` 返回多条；每条携带独立 `member_id`、`team_id`、`member_role`、`member_status`。O-SIM 逻辑应以 `(issuer, sub)` 识别游戏账号，以 `memberships[].team_id` 识别队伍权限，不得因多队伍而拆成多个账号。
