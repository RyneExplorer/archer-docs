# SQLite

接入 SQLite 文件数据库，适合读取随设备或系统导出的单文件库。

SQLite 的表单中没有主机、端口和身份凭证，只需填写：

![SQLite 表单](../../assets/data-access/data-sources/add-datasource-sqlite-dialog.png)

- **SQLite 文件的服务器绝对路径**（必填）：例如 `/data/sources/events.sqlite`。文件必须位于运行 Archer 的机器上。

SQLite 支持语义建模、AI 建模和指标查询。

添加步骤和通用字段见[数据库](index.md#add)。
