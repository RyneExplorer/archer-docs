# Archer 用户文档

使用 MkDocs Material 构建的简体中文用户手册，面向安装桌面版或使用团队网页版的用户。站点内容位于 `docs/`，导航定义在 `mkdocs.yml`。这个项目可以独立构建，无需启动 Archer。

## 在本地预览

需要 Python 3.11 或更新版本，以及 [uv](https://docs.astral.sh/uv/getting-started/installation/)。在本目录运行：

```sh
uv run --locked mkdocs serve
```

浏览器打开 [本地预览](http://127.0.0.1:8000/)。修改 Markdown 后，预览会自动刷新。

## 构建站点

```sh
uv run --locked mkdocs build --strict
```

构建会检查站内链接和标题锚点。静态文件输出到 `site/`。

## 添加文档

1. 在 `docs/` 下对应栏目新建 Markdown 文件。页面用中文，文件名用小写英文和连字符。
2. 在 `mkdocs.yml` 的 `nav` 中添加页面。站内链接使用指向 `.md` 文件的相对路径。
3. 用读者要完成的任务作为标题。写清楚从哪里进入、点什么，以及如何确认成功。截图放在 `docs/assets/` 下，按主题整理。
4. 对照目标 Archer 版本确认界面文案，再执行严格构建。
