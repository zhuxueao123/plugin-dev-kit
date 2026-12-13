# 使用 CLI 预览分析和保存个人报表

使用有业务访问权限的用户身份登录。执行 `asapflow ai-assistant capabilities` 获取当前用户可用的对象、列表和字段。只使用相应列表的 `fieldCodes`，场景标识取自列表的 `code`。预览需要 `analytics.use`，保存还需要 `analytics.save`。这两条命令不调用模型。

以下示例统计各部门的维修费用。先把示例中的编码替换成实际编码，将定义保存为 `analysis.json`。

```json
{
  "target": {"entityCode":"repair","featureCode":"repairList","scenarioCode":"list"},
  "payload": {
    "op":"sum","field":"cost","group":"lookup_department","chart":"bar",
    "lookups":[{
      "entityCode":"equipment","featureCode":"equipmentList","scenarioCode":"list",
      "left":"equipmentCode","right":"code","field":"department","alias":"lookup_department"
    }]
  },
  "filters": {}
}
```

运行 `asapflow bi preview-analysis --input analysis.json` 预览。对应接口为 `POST /api/analytics/preview`。仅需单表分析时省略 `lookups`，例如计数可用 `{"op":"count"}`。

明确需要保存时，将完整定义放入 `analysis` 属性，同级提供 `name`。运行以下命令保存至个人报表。

```sh
jq '{name:"按部门汇总维修费用",analysis:.}' analysis.json > report.json
asapflow bi save-report --input report.json
```

对应接口为 `POST /api/analytics/reports`。保存时重新校验，系统库仅保存定义及归属等信息。再次打开按查看者权限重新查询。

## 只读关联的统计口径

- 每条主记录保留一行。主列表的 `left` 匹配关联列表的 `right`，取 `field` 作为分组维度。两侧分别校验列表权限、可见字段和数据范围。
- 最多三个关联列表，均从主列表出发。只支持同类文本、整数或 UUID 键。文本精确匹配，空键不匹配。未匹配记录计入空组，右侧非空键重复则停止。
- `alias` 使用 `lookup_` 加 1 至 48 个英文字母、数字或下划线，须唯一且不可覆盖已有字段。仅可在 `group` 或 `dimensions` 中引用。
- 逐列表读取并在应用内存中匹配，不创建临时表，不更新业务记录或实体元数据。每个列表在内存计算前最多读取 10000 条授权记录，超限或分页不完整时拒绝输出部分结果。

## 探查列表字段

用 `asapflow bi profile-field --input profile.json` 调用 `POST /api/analytics/profile`。例如查看设备主列表的部门字段分布。

```json
{
  "target": {"entityCode":"equipment","featureCode":"equipmentList","scenarioCode":"list"},
  "field":"department"
}
```

范围为当前账号可读且满足列表默认条件的记录，不包含上一轮问题中的临时筛选。返回总数、缺失数、非空不同值数量和取值频次。超过 32 种值或包含超过 80 字符的文本时，`valuesOmitted` 为真，只返回汇总。请勿将空的 `values` 解释为零条记录。本机助手可使用 `get_field_values`，平台不会把这份分布自动送给第三方模型。

## 组合筛选

将以下内容作为分析定义的 `payload`，替换实际字段编码后即可预览。示例统计两个部门中可用且轴数至少为 3 的设备数量。

```json
{
  "op":"count",
  "group":"department",
  "where":{"all":[
    {"field":"department","op":"in","value":["一车间","二车间"]},
    {"field":"available","op":"eq","value":true},
    {"field":"axes","op":"gte","value":3}
  ]}
}
```

- `all` 要求全部满足，`any` 要求至少一个满足，`not` 对一个子条件取反。深度最多 6 层，共 64 个节点，每个条件数组最多 32 项。
- 可用 `eq`、`ne`、`in`（最多 100 个值）、文本 `contains` 和数值 `gt/gte/lt/lte`。空值不满足这些比较。用 `{"field":"department","op":"isNull"}` 匹配空值或缺失字段。日期范围沿用分析计划的时间窗口。
- 条件与原有 `filters` 取交集，先筛选再聚合。只允许主列表可读的直接字段。当前采用内存筛选，读取上限按筛选前的授权记录计算。

### 多组件驾驶舱和个人 Skill

[车间示例](../../tools/analytics-acceptance/board.json) 展示如何分别按车间汇总完工量和计划量，再计算比率。接入客户环境前，从当前账号的业务列表元数据获取实际 target 和字段编码。可使用同一条 `asapflow bi preview-analysis --input analysis.json` 预览。

- 根节点提供 target，payload.panels 包含 1 到 12 个组件。每个普通组件可指定自己的 target 和单图 payload。payload.where 对各列表同时生效。各组件独立校验当前权限，任一列表不支持的条件都会导致请求失败。
- 公式的 left、right 指向前面两个单指标组件的 id。op 可用 add、sub、mul、div。分组计算必须显式指定 align 为 category，按分组名称精确匹配，需先确认两端口径一致。缺失值或除零留空，不支持用 Top N 结果计算。format 为 percent 时 0.8 展示为 80%。
- 将分析定义放在保存请求的 analysis 下，附加 analysis.method 可保存为个人 Skill。它复用已校验的分析步骤，每次打开重新取数。个人 Skill 禁止分享。更新时携带打开接口返回的 origin.id 作为 replaceId 和 origin.revision 作为 revision。遇到 409 请重新打开或另存。
