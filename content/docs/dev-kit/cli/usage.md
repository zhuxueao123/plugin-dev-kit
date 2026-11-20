# Asapment CLI 使用说明

## 1. 配置文件

CLI 会优先读取可执行文件同目录下的：

- `config.json`

最小配置格式：

```json
{
  "baseUrl": "http://127.0.0.1:5189",
  "token": "replace-with-user-service-token"
}
```

说明：

- `baseUrl` 填后端 API 地址
- `token` 填平台生成的 Service Token
- Service Token 由当前登录用户在后台创建
- Service Token 调用时会动态继承创建者当前的角色权限、菜单权限和数据范围
- 普通用户只能管理自己的 token，管理员可以管理全部 token

## 1.1 术语

- `feature`：功能，例如“供应商管理”“订单管理”
- `scenario`：场景，是功能下的页面/视图，例如 `list`、`detail`
- `action`：动作，是场景中的按钮或操作，例如“新建”“编辑”“删除”“查看”

说明：

- `action` 不等于 `scenario`
- 默认情况下，一个功能可以包含多个场景；一个场景可以绑定多个动作

## 1.2 CLI 与平台版本

CLI、平台后端和平台前端分别构建。`asapflow --version` 只表示当前机器上的 CLI 版本，不能用来判断目标实例是否已经更新平台镜像。CLI 0.2.11 起，`asapflow auth health-check` 会在新版服务端返回 `version/revision/buildId/environment`；也可直接访问只读接口 `GET /api/system/version`。

排查运行页行为时应同时确认实例实际使用的镜像标签/镜像 ID，并观察浏览器请求。带明细表的业务表单在新版中通过以下运行时接口读取明细实体元数据：

```text
GET /api/runtime-meta/entities/<明细实体编码>?featureCode=<功能编码>&scenarioCode=<场景编码>
```

如果浏览器仍请求 `/api/meta/entities/<明细实体编码>` 并返回 403，说明加载的是旧版前端资源，而不是缺少实体级权限。不要为规避该问题给普通用户授予 `system.metadata.manage`；应升级平台前后端镜像，并在升级后重新登录、强制刷新浏览器资源。

## 2. 调用方式

CLI 对外只保留按模块分组的命令，不再提供单独的 `run <capability>` 别名层。

### 2.1 分组命令

适合人工使用：

```bash
asapflow auth whoami
asapflow system create-entity --input customer.entity.json
asapflow system create-entity --if-exists skip --input customer.entity.json
asapflow system add-feature-fields --code customer_management --input add_feature_fields.json
asapflow system create-scenario --feature-id <feature-id> --input order-in-progress.scenario.json
asapflow identity create-role --input sales-role.json
asapflow identity set-password-policy --input set_password_policy.json
asapflow number-rule bind-field --entity-code sales_order --field-code order_no --rule-code sales_order_no
asapflow workflow create-definition --input create_workflow.json
asapflow workflow publish-definition --definition-id <id> --input publish_workflow.json
asapflow workflow list-workbench --view cc
asapflow workflow start-instance --input start_workflow_instance.json --cc-user-id <user-id>
asapflow number-rule create --input create_number_rule.json
asapflow number-rule preview --input preview_number_rule.json
asapflow bi create --input create_bi_dashboard.json
asapflow bi execute-query --dashboard-id <dashboard-id> --input execute_bi_query.json
asapflow bi publish --dashboard-id <dashboard-id> --input publish_bi_dashboard.json
asapflow data query-records --entity-code customer --input customer.query.json
asapflow plugin init --code supplier_guard --name "供应商校验插件"
asapflow plugin workspace-status
asapflow plugin pull-package --output-file plugins.zip
asapflow plugin package --source ./plugins --output-file plugins.zip
asapflow plugin deploy-package --file plugins.zip --mode replace --build-frontend --reload-backend --strict-docs
```

无过滤条件时可直接运行 `asapflow data query-records --code customer`，默认读取第一页。实体参数也接受 `--entity-code`，记录命令的记录标识接受 `--id` 或 `--record-id`。

创建实体的 JSON 支持 `auditEnabled` 和 `status`。留痕适用于默认业务数据源的表实体；省略状态时默认使用 `draft`。

新建功能时，自动生成的列表标题使用「功能名＋列表」，表单标题使用功能名，说明留空。已有场景的标题可继续通过场景配置维护。

AI Assistant 从能力查询开始，再按需要解析、预览或执行：

```bash
asapflow ai-assistant capabilities
asapflow ai-assistant parse --input parse-request.json
asapflow ai-assistant preview --input preview-request.json
asapflow ai-assistant execute --input execute-request.json
```

`parse` 请求包含 `provider`，以及 `message` 或结构化 `intent`。`preview` 请求包含 `intent`。`execute` 使用执行所需的 `intentId`、`intentToken` 或 `intent`，需要确认的操作应沿用预览返回的标识和令牌。各命令使用当前登录身份及其权限。

字典创建示例：

```bash
asapflow dictionary create --json '{"code":"ASC_GRADE","description":"筛选结论","value":[{"label":"A 合格","value":"A","orderIndex":0}]}'
```

字典请求使用 `code`、`description` 和 `value`，字典条目的显示名放在 `value[].label`。JSON 属性错误会在响应中提供 `message` 和 `path`，例如 `$.fieldGroups[0].form.label`。该示例应将 `label` 移入 `form.extraMetadata`，再按建模参考检查同级字段。

对外客户使用前，先用独立的客户账号验证数据范围。分别测试列表、直达记录、修改和导出，并检查其他客户的记录 ID 无法访问。通用业务场景需要登录。访问详情时，服务端会记录 `AccessAudit:record.read.detail`，可用其中的用户、实体和记录 ID 排查访问记录。实体的 `auditEnabled` 用于变更留痕。

字段的查看权限和脱敏可由实体字段的安全元数据配置。附件可通过 `configuration get-file-storage` 查看当前存储状态。外部智能体可通过服务账号调用获授权的数据接口；平台内 AI Assistant 的能力可通过登录后的 `/api/ai-assistant/capabilities` 查看。

`query-records` 的 `pageIndex` 从 `0` 开始。需要验证场景固定过滤时，在请求体同时传 `featureCode` 和 `scenarioCode`，运行时会自动合并该场景的固定过滤：

```json
{
  "featureCode": "BD_ITEM",
  "scenarioCode": "GMSTOCK",
  "pageIndex": 0,
  "pageSize": 20
}
```

迁移旧业务数据且必须保留原编号时，创建记录应显式增加 `--preserve-number-values`；该选项仅跳过本次创建的编号规则，不改变实体上的规则绑定：

```bash
asapflow data create-record --entity-code BD_B_ITEM --input record.json --preserve-number-values
```

`record.json` 直接使用扁平字段对象，不需要 `{ "data": ... }` 包装：

```json
{
  "CODE_VEND": "VCH0001",
  "NAME_VEND": "示例供应商"
}
```

`--preserve-number-values` 只表示保留请求中传入的编号、跳过本次编号规则覆盖，不改变请求体结构，也不解除实体上的编号规则绑定。完整文件见 `examples/create_record_flat.json`。

如果在 Windows PowerShell 中从当前目录运行，可执行文件应写成：

```powershell
.\asapflow.exe auth whoami
.\asapflow.exe auth health-check
```

原因：

- PowerShell 默认不会从当前目录自动解析可执行文件
- 如果 `asapflow.exe` 不在 `PATH` 中，就必须显式写 `.\`

如果你同时放置了 `asapflow.ps1` 包装脚本，PowerShell 中更推荐：

```powershell
.\asapflow.ps1 auth whoami
.\asapflow.ps1 data query-records --entity-code customer --input query_records.json
```

说明：

- `asapflow.ps1` 会自动调用同目录下的 `asapflow.exe`
- 如果未显式传 `--output`，脚本会自动使用系统临时目录中的临时文件接收 JSON，再把内容输出回 PowerShell
- 这比直接运行原生 `.exe` 更适合部分 AI 工具或 VS Code 终端工具层

macOS / Linux 下如果同时提供了 `asapflow.sh`，也推荐优先调用：

```bash
./asapflow.sh auth whoami
./asapflow.sh data query-records --entity-code customer --input -
```

## 3. 输入方式

所有命令优先使用 JSON 输入。

支持两种方式：

1. 文件输入

```bash
asapflow system create-entity --input customer.entity.json
```

2. 内联 JSON

```bash
asapflow data query-records --entity-code customer --json "{\"pageSize\":20}"
```

说明：

- CLI 现在会尽量容忍外层再包一层单引号或双引号的写法
- 但在 Windows 终端和 AI 工具场景下，仍然优先推荐 `--input <json-file>`
- 复杂 JSON 不建议长期依赖内联字符串
- 如果输入只是一次性临时数据，推荐使用 `--input -` 从标准输入读取，避免在客户仓库里生成临时 JSON 文件

Windows PowerShell 示例：

```powershell
@'
{
  "pageSize": 20
}
'@ | .\asapflow.ps1 data query-records --entity-code customer --input -
```

macOS / Linux 示例：

```bash
cat <<'EOF' | ./asapflow.sh data query-records --entity-code customer --input -
{
  "pageSize": 20
}
EOF
```

系统字典的写入字段名是单数 `value`，值可以是数组或对象；不要使用 `values`：

```json
{
  "code": "order_status",
  "value": [
    { "label": "草稿", "value": "draft" },
    { "label": "完成", "value": "done" }
  ],
  "description": "订单状态"
}
```

请求 JSON 中出现接口未定义的字段时，服务端会返回 400，不会再静默忽略拼写错误。

## 4. 输出方式

默认情况下，CLI 将 JSON 结果输出到标准输出。

如果 AI 工具或终端环境无法稳定捕获 Windows `.exe` 的标准输出，推荐统一使用：

```powershell
.\asapflow.exe --output result.json auth whoami
.\asapflow.exe --output result.json data query-records --entity-code customer --input query_records.json
```

如果同时提供了 `asapflow.ps1`，也可以直接让 AI 优先调用：

```powershell
.\asapflow.ps1 auth whoami
.\asapflow.ps1 system create-entity --input create_entity.json
```

说明：

- `--output` 是全局参数，所有命令都支持
- 所有通过 `--input` 读取的 JSON 以及插件 manifest 均支持 UTF-8 BOM
- `system list-entities --limit 1` 和 `system list-features --limit 1` 可用于快速连通性检查，避免输出完整元数据集合
- 成功时写入成功 JSON
- 失败时写入失败 JSON
- 这样 AI 工具只需要读取文件，不依赖终端 stdout 捕获
- 如果必须显式指定 `--output`，建议写入系统临时目录，不要写到客户代码仓库根目录
- Windows PowerShell 5.1 读取 `--output` 文件时建议显式指定 UTF-8：

```powershell
Get-Content -Path result.json -Raw -Encoding UTF8 | ConvertFrom-Json
```

## 5. 输出格式

CLI 统一输出 JSON。

成功示例：

```json
{
  "success": true,
  "command": "system.create_entity",
  "data": {}
}
```

失败示例：

```json
{
  "success": false,
  "command": "system.create_entity",
  "error": {
    "message": "..."
  }
}
```

## 5.1 迁移编排建议顺序

如果目标是把老系统功能迁到 Asapment，推荐让 AI 按这个顺序调用：

1. `system create-entity`（迁移重跑时可加 `--if-exists skip`）
2. `system add-entity-fields`
3. `system update-entity` / `system update-entity-field` / `system delete-entity-field`
4. `system create-feature`（迁移重跑时可加 `--if-exists skip`）
5. `system add-feature-fields`（推荐专门用于给已有 feature 增量补字段）
6. `system update-feature`
7. `system create-scenario` / `system get-scenario-edit-model` / `system update-scenario` / `system patch-scenario` / `system restore-scenario-backup`
8. `system create-action` / `system update-action`
9. `system create-menu` / `system update-menu`（迁移重跑时 `create-menu` 可加 `--if-exists skip`，按非空 `code` 判重）
10. `number-rule create`
11. `number-rule bind-field`
12. `identity create-role`
13. `identity create-user`
14. `identity add-user-roles`（`assign-user-roles` 是兼容别名，均只追加；全量替换必须使用 `replace-user-roles --confirm-replace`）
15. `identity set-password-policy`

`system update-action` 是整包更新。修改名称等单个属性前，先用 `system list-actions` 读取原动作，并提交包含 `code`、`name`、`actionType`、`executionMode`、`permissionCode` 在内的完整定义。

手动调用插件能力时，请把业务输入放在 `payload` 中：

```bash
asapflow plugin invoke --plugin-code agent_mail --capability-code send --json '{"payload":{"subject":"test"}}'
```

调用 `scenario.action.execute` 能力时，需要显式补充场景上下文，例如：

```bash
asapflow plugin invoke --plugin-code zmc_core --capability-code ping --json '{"payload":{},"context":{"feature":{"code":"zmc"},"scenario":{"code":"list"},"selection":{"ids":[]}}}'
```

计划任务的 cron 与每天固定时间按请求中的 `timeZone` 解释，使用 IANA 时区编码；未提供时默认为 `Asia/Shanghai`：

```json
{
  "code": "daily_probe",
  "name": "每日探针",
  "status": "active",
  "scheduleType": "cron",
  "cronExpression": "0 8 * * *",
  "timeZone": "Asia/Shanghai",
  "pluginCode": "zmc_core",
  "capabilityCode": "ping",
  "payload": {},
  "params": {},
  "metadata": {}
}
```

迁移期间如果修改了数据源连接配置，或者在数据库中重建了表、视图、存储过程，可主动释放平台连接缓存：

```bash
asapflow data-source refresh
```

## 6. 重要规则

1. 创建实体、功能、菜单等建模能力，默认不要求显式指定 `dataSourceCode`
2. `add-entity-fields` 会把对象型 `metadata` 序列化为后端契约要求的 JSON 字符串，并按数据类型忽略无效的 `length/precision/scale`；`decimal` 必须同时提供 `precision` 和 `scale`；批量失败时错误会指明字段编码和输入序号
3. `workflow start-instance` 支持两种抄送写法：
   - 在 JSON 请求体中写 `ccUserIds`
   - 在命令行追加多个 `--cc-user-id`
4. `workflow list-workbench --view` 当前允许值为 `todo`、`started`、`done`、`cc`、`finished`
5. 创建 feature 时，如果它对应某个实体，应传 `entityCode`
6. 创建 feature 时，如果包含字段且未显式关闭默认场景初始化，系统会默认创建 `list` 和 `detail` 场景；如果 `fields` 为空，CLI 默认跳过默认场景和默认动作初始化
7. 默认情况下，`list` 场景会自动附带四个系统动作：`create`、`edit`、`delete`、`view`
8. 如果客户明确要求不要这四个系统动作，应在 `create-feature` 输入中传 `includeDefaultListActions = false`
9. 查询和写入已有实体的数据时，不需要关心业务库
10. 业务库路由由服务端根据元数据自动解析
11. 插件命令只操作本地工作目录，除 `plugin reload` 这类运行管理命令外，不直接作用于服务器源码
12. 插件工作区允许通过受控压缩包方式从服务器下载、在本地修改后再上传部署；这不等同于在线编辑服务器源码
13. 创建流程时，优先走 `workflow create-definition -> workflow publish-definition`
14. 流程实例跳转到业务页面时，建议在发起输入中补齐 `featureCode`、`scenarioCode`、`mode`
15. 需要自动编号时，先创建编号规则，再在实体字段 `metadata.generator` 中引用 `ruleCode`
16. `create-feature` 只会创建默认 `list` / `detail` 场景，不会自动把子表实体挂成表单明细区
17. 如果旧功能存在主表 + 子表结构，必须额外执行 `system update-scenario`，在 `detail` 场景的 `metadata.detailTables` 中显式配置子表
18. `metadata.detailTables` 至少要包含 `entityCode`、`relation.parentKey`、`relation.childKey` 和 `columns`
19. 场景局部修改优先使用 `system patch-scenario`；需要整包更新时，先用 `system get-scenario-edit-model` 读取可写结构。`system update-scenario` 默认要求请求显式包含 `fieldGroups`（或 `fields`）和 `actions`；只有确实要清空遗漏集合时才使用 `--allow-destructive-replace`
20. 给用户增加角色使用 `identity add-user-roles`。它会先读取现有角色并合并输入；不要为了增加角色使用全量替换。只有已经取得用户完整角色列表并明确需要删除遗漏角色时，才使用 `identity replace-user-roles --confirm-replace`
21. `identity update-role` 默认将 `permissionCodes`、`dataScopeIds` 与现有集合合并。只有明确需要删除现有权限或数据范围时才增加 `--allow-destructive-replace`，此时输入数组必须是期望保留的完整集合
20. 表单场景如果要支持提交保存，必须显式为该场景配置 `save` 动作；仅有 `create/edit/view` 跳转并不会让表单页自动出现保存按钮
21. 如果表单字段很多，或旧平台已经有字段块/分组，应在表单场景 `metadata.formLayout` 中配置 `type = tabs`；示例见 `examples/update_detail_scenario_tabs.json`
22. 删除菜单、动作、场景、功能和实体时，应按引用关系从外到内处理，例如先删除菜单，再删除功能，最后删除实体
23. `system delete-entity` / `system delete-feature` 支持用 `--code` 自动解析 ID；`system delete-entity-field` 支持用 `--entity-code` + `--field-code`；`system delete-menu` / `system delete-action` / `system delete-scenario` 使用 ID 删除
24. 给已有 feature 补字段时，优先使用 `system add-feature-fields`；如果走 `system update-feature` 并包含 `fields`，CLI 也会按 `fieldKey` 自动做新增/更新同步
   - `fields` 可使用最小请求结构：`fieldKey/displayName/dataType/sourceField/isIdentifier`。
   - CLI 会忽略读回 DTO 的字段 `id`，并把对象型 `sourceConfig/validationRules/metadata` 转成后端要求的 JSON 字符串；只改显示名时仍建议只提交待修改字段，示例见 `examples/update_feature_field_labels.json`。
25. `bi update` 会整包更新看板草稿；修改前必须先执行 `bi get` 并保留未修改的查询和组件
26. `bi execute-query` 默认执行草稿查询，只有显式增加 `--published` 才执行发布版本
27. BI 查询支持 SQL、插件接口和静态数据；SQL 必须使用参数绑定，CLI 不在本地执行 SQL，数据库类型识别和安全校验都由后端完成
28. BI 主页绑定使用 `bi save-homepage-binding`，不要写进看板 `definition` JSON
29. 场景动作位置以 `layoutSlot` 为准：工具栏使用 `toolbar-primary` / `toolbar-secondary`，行内使用 `row-primary`，需要两处展示时使用 `both`；`metadata.placement` 仅用于旧配置兼容
30. 场景动作的图标、颜色、变体和尺寸写入 `metadata.ui.icon/color/variant/size`；不要依赖执行动作后才返回 UI 覆盖来补齐静态样式
31. UUID 引用字段配置 `relation.entity`、`targetField = id` 和可选 `displayFields` 后，列表会批量解析显示名称；业务键引用仍使用显式 `sourceType = related` 字段
32. `lifecycleHooks.afterLoad.pluginBinding` 应绑定 slot 为 `scenario.load.post` 的能力；表单收到当前模型，列表收到当前页 `records/pageIndex/pageSize`
33. 普通用户读取 `detailTables` 明细实体元数据只需要当前功能访问权限或对应场景访问权限。平台仅放行当前场景实际引用的实体，不需要 `system.metadata.manage`
34. CLI 版本与平台镜像版本独立；看到旧接口路径或旧页面行为时先确认实例镜像和浏览器静态资源，不要通过扩大角色权限掩盖版本不一致

## 7. 修改已有功能/场景时的建议

1. 先读取当前定义，再修改
2. 修改 feature 时，保留正确的 `entityCode` / 实体绑定；如果使用更新命令，输入中仍建议显式提供 `entityCode` 或当前 `dataSourceName`
3. 修改 scenario 时，优先参考：
   - `examples/update_feature_reference.json`
   - `examples/update_scenario_reference.json`
4. 不要只凭想象发送残缺的 `actions` 或 `fieldGroups`
5. 如果 feature 有主从表，不要假设子表实体创建完成后，表单页会自动出现明细列表
6. 如果编辑的是 `form/detail` 场景，确认 `actions` 中包含 `save`；场景配置页里看到建议勾选并不代表已经落库
7. `system update-feature --feature-id <id>` 场景已兼容；CLI 会内部解析 feature 列表后再执行更新，不再依赖后端按 id 的读取接口
8. 如果编辑的是字段较多的 `form/detail` 场景，确认 `metadata.formLayout` 已保留或补齐；缺失时运行页会回退为平铺表单
9. 旧平台维护列表场景如果携带 `formLayout/detailTables`，必须同步到新建/编辑/查看实际跳转的默认 `detail` 场景；使用导出物 `default_detail_scenario_patch_seed.json` 时，先解析目标场景 ID，再提交其中的 patch 请求体，并单独解析真实 `save` action ID
10. 修改场景动作时保留 `layoutSlot` 和 `metadata.ui`；工具栏动作不会自动出现在行内，只有 `both` 才会同时显示
11. 配置 `detailTables` 后用普通业务账号打开新建、编辑和查看表单，确认明细实体请求走 `/api/runtime-meta/entities/...`；不要只用管理员账号验收
