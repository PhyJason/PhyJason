![像素工作台](./assets/workbench.png)

# PhyJason

我开发 Windows 桌面应用和浏览器扩展，主要解决开发工具启动、代理配置和网页数据查询中的实际问题。

**中文** · [English](./README.en.md)

[桌面软件](#桌面软件) · [浏览器扩展](#浏览器扩展)

## 桌面软件

### TrayLark · 云雀启动器

TrayLark 基于 C#、WPF 和 .NET Framework 4.8 开发，支持从 Windows 系统托盘启动开发工具，并为每个应用单独配置代理。

启动 Antigravity 时，TrayLark 通过 Windows Shell 接口读取快捷方式中的目标路径、参数和工作目录。用户可以追加启动参数，无需修改原始快捷方式。

[![TrayLark 主界面，展示各应用的代理开关和启动入口。图中状态为示例数据。](./assets/traylark-preview.png)](./assets/traylark-preview.png)

[Windows 自动化测试](https://github.com/PhyJason/TrayLark/actions/runs/49981708974)覆盖参数顺序、中文工作目录和原始快捷方式完整性。

[源代码](https://github.com/PhyJason/TrayLark) · [Windows x64 下载 · v1.4.0 预发行版](https://github.com/PhyJason/TrayLark/releases/tag/v1.4.0)

## 浏览器扩展

### TabProxy · 浏览器代理管理

基于 Chromium Manifest V3 和 `chrome.proxy` API 开发。用户可按标签页切换代理，扩展根据活动标签页和目标域名应用固定代理或 PAC 规则。浏览器共享代理设置，标签页之间不保证完全隔离。

[源代码](https://github.com/PhyJason/TabProxy) · [路由测试](https://github.com/PhyJason/TabProxy/blob/main/test/tab-proxy.test.js) · [下载 v2.3.0](https://github.com/PhyJason/TabProxy/releases/tag/v2.3.0)

### 帮我看看 · Look For Me

面向 Chrome 和 Edge 的网页 AI 助手，基于 Manifest V3，沿用 dsh-webmcp 的工具发现与调用策略。扩展可连接 DeepSeek API，通过网页提供的 WebMCP 工具查询结构化数据。

内置目录示例中，使用 `search_catalog` 查询 `Bridge`，返回一项匹配结果 `WebMCP Bridge Kit`。

[源代码](https://github.com/PhyJason/look-for-me-) · [查询示例](https://github.com/PhyJason/look-for-me-/blob/main/demo/webmcp-demo.html) · [下载 v1.2.0](https://github.com/PhyJason/look-for-me-/releases/tag/v1.2.0)
