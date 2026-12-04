# 度量

度量（Measures）用来定义业务指标的计算口径。把「总产量」「完工率」「不良率」等指标写成语义模型里的度量后，AI 回答问题时会直接按统一公式生成 SQL，避免每次计算口径不一致。

## 配置度量指标 { #measures }

1. 在「语义模型」标签页打开一个模型，向下滚动到「度量指标 (Measures)」区块。
2. 点击「添加业务度量」新增一条指标，或在已有指标上修改。
3. 填写指标名称、聚合公式和业务描述，然后点击编辑器右上角「保存生效」。

![度量指标编辑](../../assets/data-access/semantic-modeling/measure-entity-association-editor.png)

**字段说明**：

- **指标名称**（必填）：指标的唯一标识，建议使用清晰的英文或业务缩写（如 `total_production_qty`、`completion_rate`）。
- **聚合公式**（必填）：先用聚合函数读取字段，再做算术运算。常见写法：
  - 基础聚合：`count(*)`、`sum(qty)`、`avg(completion_qty)`
  - 复合计算：`sum(completion_qty) / sum(qty)`（完工率）
  - 进阶聚合：`weighted_avg(price, weight=quantity)`、`trimmed_mean(revenue, low=0, high=1000000)`
- **业务描述**：用中文说明指标含义和业务口径（例如「完工数量合计与生产数量合计的比值」），帮助 AI 在提问时准确匹配到该指标。

## 公式校验与除零保护 { #validation }

编辑公式时，系统会自动编译并校验字段绑定：

- 输入框右侧显示绿色对勾，表示编译通过且引用的字段有效。
- 如果公式引用了不存在的字段或语法有误，输入框下方会提示具体错误原因。
- 包含除法的公式（如 `sum(completion_qty) / sum(qty)`）会自动启用除零保护（在生成的 SQL 中使用 `NULLIF`），防止分母为 0 时查询报错。

## 自定义聚合 { #aggregations }

当多个指标需要复用同一套带条件的聚合逻辑时，可以在「自定义聚合 (Custom Aggregations)」区块定义可复用模板：

1. 点击「添加自定义聚合」，填写模板名称和聚合公式模板。
2. 在公式中用 `{value}` 接收调用处传入的字段，用 `{参数名}` 声明额外参数。例如：
   - `COUNT(CASE WHEN {value} = 2 THEN 1 END)`
   - `AVG(CASE WHEN {value} BETWEEN {low} AND {high} THEN {value} END)`
3. 点击「添加参数」声明模板中的参数，并可选填默认 SQL（留空则调用时必须按名传参）。
4. 在上方的度量指标公式中按模板名称调用即可。

## 验证度量结果 { #verify }

保存模型后，点击编辑器顶部的「查询预览」：

1. 在左侧勾选一个或多个刚配置好的度量指标（也可以在下方输入临时别名和公式测试新口径）。
2. 选择一个[维度](dimensions.md)作为分组条件，点击「预览 SQL」检查生成的聚合 SQL，或点击「运行查询」核对真实返回数值。

详细操作见[查询预览](index.md#preview)。
