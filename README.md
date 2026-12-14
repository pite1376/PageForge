# PageForge

一个面向内容与效率工具的项目合集（原名 Digital Toolbox，2026-12-14 随主项目统一改名为 PageForge）。每个项目位于 `projects/` 下的独立子目录，共享一套项目展示首页和 GitHub Pages 发布流程。

## Projects

### PageForge 页面工坊

一站式网页内容采集、清洗、整理与导出工具。

- Chrome / Edge 侧边栏扩展（Manifest V3）
- 网页正文和图片抓取
- 飞书/Lark 虚拟滚动文档增强采集
- 文本清洗与 JSON 处理
- Word、Markdown、TXT 导出
- 独立静态网页版
- 当前版本 **0.5.1**，发布包见 [Releases](https://github.com/pite1376/PageForge/releases)（Chrome 与 Edge 同包，分别以 `-chrome.zip` / `-edge.zip` 提供）

详细文档见 [`projects/pageforge/README.md`](projects/pageforge/README.md)。

## Repository layout

```text
projects/pageforge/extension/  浏览器扩展与同源网页版
projects/pageforge/store/      商店上架资料与发布包
portal/                        项目合集首页
.github/workflows/             GitHub Pages 部署
```

## License

[MIT](LICENSE)
