# O-SIM 对接评审与验收

2026-12-22 · O-SIM 侧维护 · 基线 `8dc93b0` · [接入决策](DECISIONS.md) · [执行记录](IMPLEMENTATION.md)

四项 P0 的接口约定已对齐。平台侧请先处理 R1，再同步 R2、R3 的测试文字。以下均为文档评审，尚未联调。修订后请在执行记录回填提交、用例与结果，O-SIM 按相同样本复核。

## R1

**P1-7 · 生成客户端前修正 `POST /oauth/token` 的成功响应模型。**

[现有响应定义](https://github.com/Yao-Sketch/sztu-orienteering-osim-integration/blob/8dc93b0c3d9797868fa637741daa7c68fcd4df94/osim-integration/openapi.yaml#L190-L204)以 `oneOf` 组合三种响应。按[分支定义](https://github.com/Yao-Sketch/sztu-orienteering-osim-integration/blob/8dc93b0c3d9797868fa637741daa7c68fcd4df94/osim-integration/openapi.yaml#L754-L800)，授权码分支要求 `id_token`，允许 `refresh_token`。刷新分支要求 `refresh_token`，也允许 `id_token`。[平台给出的成功示例](https://github.com/Yao-Sketch/sztu-orienteering-osim-integration/blob/8dc93b0c3d9797868fa637741daa7c68fcd4df94/osim-integration/api-reference.md#L124-L140)含两者，同时命中这两个分支。[JSON Schema 的 oneOf](https://json-schema.org/understanding-json-schema/reference/combining) 只允许恰好命中一个分支，严格校验会拒绝正常登录。

### 建议修订

1. 请求体保留按 `grant_type` 区分的三个分支。响应外层只区分互斥的用户和服务两类，保持现有成功报文字段不变。
2. 用户响应内部用 `anyOf` 接受授权码或刷新响应，排除服务专用 `scope=osim.accounts.read`。服务响应要求该专用范围，并显式禁止出现 `id_token` 或 `refresh_token`。只把最外层改成 `anyOf` 会使带用户令牌的服务响应也被接受。
3. 结合请求上下文做第二层断言。授权码换码须返回 ID Token，授予 `offline_access` 时还须返回刷新令牌。刷新成功须返回轮换后的刷新令牌，可以同时返回新 ID Token。服务请求只接受服务响应。无需给成功响应新增 `grant_type`。
4. 将正反例补入契约测试。请分别校验通用响应结构和请求对应的授权规则。平台可采用产生同样校验结果的其他建模方式。

### 复现与验收

从上述 OpenAPI 取 200 的 `application/json` 模型及其引用的 4 个 Schema，按 JSON Schema 2020-12 校验。以平台示例为起点，按表增删字段。服务样本使用专用范围，用户样本使用用户范围，其余公共字段保持有效。

| 虚构样本 | 当前模型 | 修订后预期 |
| --- | --- | --- |
| 1. 平台原示例，同时有 ID 和刷新令牌 | **拒绝，命中两个分支** | 通过 |
| 2. 刷新仅返回新刷新令牌，不带 ID 令牌 | 通过 | 通过 |
| 3. 首次换码未授予 `offline_access`，带 ID 令牌，无刷新令牌 | 通过 | 通过 |
| 4. 服务响应只含公共字段和专用范围 | 通过 | 通过 |
| 5–7. 服务响应额外带 ID 令牌、刷新令牌或两者，分别校验 | 均拒绝 | 均拒绝 |
| 8. 用户响应同时缺少 ID 和刷新令牌 | 拒绝 | 拒绝 |
| 9. 原示例缺少 `access_token` | 拒绝 | 拒绝 |

O-SIM 以 PowerShell `Test-Json` 在内存中分别校验了现有模型和上述候选模型。现有模型 8/9 符合预期，候选模型 9/9 符合预期。这里只验证响应结构。授权类型是否正确、刷新是否实际轮换，仍须单独验收。

## R2

**测试文字 · 区分平台回调与设备唤起。** [testing.md §5.1](https://github.com/Yao-Sketch/sztu-orienteering-osim-integration/blob/8dc93b0c3d9797868fa637741daa7c68fcd4df94/osim-integration/testing.md#L143-L144) 中“回调/深链不携带平台 Token 或授权码”容易把后端回调也排除在外。请拆成两条断言。

- 平台成功授权后，浏览器按[授权接口](https://github.com/Yao-Sketch/sztu-orienteering-osim-integration/blob/8dc93b0c3d9797868fa637741daa7c68fcd4df94/osim-integration/api-reference.md#L94-L101)将 `code` 和 `state` 送达已登记的 O-SIM 后端 HTTPS 回调。拒绝授权走错误分支，不签发授权码。
- 后端至设备的深链、App Link 或配对流程不得转发平台授权码、平台令牌或 PKCE 验证值。唤起链接只带一次性游戏票据。过期、重放和错设备领取均失败。

## R3

**测试文字 · 分开验收账号消失和授权失效。** [testing.md §5.1](https://github.com/Yao-Sketch/sztu-orienteering-osim-integration/blob/8dc93b0c3d9797868fa637741daa7c68fcd4df94/osim-integration/testing.md#L146) 把账号状态与授权查询合写为 404。请明确教练账号物理删除后，在调用方认证合法的前提下，分别验证以下结果。

- 服务客户端查[账号状态](https://github.com/Yao-Sketch/sztu-orienteering-osim-integration/blob/8dc93b0c3d9797868fa637741daa7c68fcd4df94/osim-integration/api-reference.md#L311-L337)，得到 HTTP 404 和 `ACCOUNT_NOT_FOUND`。已删除主体的 `sub` 永不复用。
- 原登录客户端[内省旧授权](https://github.com/Yao-Sketch/sztu-orienteering-osim-integration/blob/8dc93b0c3d9797868fa637741daa7c68fcd4df94/osim-integration/api-reference.md#L222-L245)，得到 HTTP 200 和 `active=false`。旧刷新令牌不能续期。O-SIM 停止相关校队权益并保留个人档案。

R2、R3 只需统一验收文字，无须增加端点或放宽权限。
