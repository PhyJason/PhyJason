![Pixel-art workstation](./assets/workbench.png)

# PhyJason

I build Windows applications and browser extensions for launching development tools, managing proxy settings and querying data on web pages.

[中文](./README.md) · **English**

[In Development](#in-development) · [Desktop software](#desktop-software) · [Browser extensions](#browser-extensions) · [GitHub Profile ↗](https://github.com/PhyJason)

## In Development

### 01　Local AI Agent & Computer Use Workflow

This project explores how enterprises can automate tasks across applications on their own infrastructure. It combines local inference through Ollama with computer use capabilities and draws on OpenAI Skydive’s interaction model.

- **Local AI Inference** — Run language and vision-language models locally.
- **Computer Use** — Interpret screens, locate interface elements and control desktop applications.
- **Skydive-inspired Interaction** — Guide tasks in real time using natural language and take control when needed.
- **MCP Integration** — Connect tools and services across applications through a common protocol.
- **Workflow Orchestration** — Coordinate multi-step tasks, conditional branches and error recovery.
- **Enterprise Deployment** — Deploy on internal networks, keep data local and audit actions.

### 02　AI Full-Stack Development Workflow *(To be continued…)*

## Desktop software

### TrayLark

TrayLark is a Windows system tray launcher built with C#, WPF and .NET Framework 4.8. It lets developers configure proxy settings separately for each application.

For Antigravity, TrayLark reads the target, arguments and working directory from a Windows shortcut through the Shell API. It can append launch arguments without modifying the original file.

[![TrayLark launch controls and per-app proxy switches, rendered with sample data](./assets/traylark-preview.png)](./assets/traylark-preview.png)

[Windows tests](https://github.com/PhyJason/TrayLark/actions/runs/49981708974) cover argument order, working directories with Chinese characters and shortcut integrity.

[Source](https://github.com/PhyJason/TrayLark) · [Download for Windows x64 · v1.4.0 prerelease](https://github.com/PhyJason/TrayLark/releases/tag/v1.4.0)

## Browser extensions

### TabProxy

Built on Chromium Manifest V3 and the `chrome.proxy` API, TabProxy lets users toggle a proxy from each tab. It uses the active tab and destination domain to select a fixed proxy or PAC rules. Tabs share browser proxy settings, so complete isolation is not guaranteed.

[Source](https://github.com/PhyJason/TabProxy) · [Routing tests](https://github.com/PhyJason/TabProxy/blob/main/test/tab-proxy.test.js) · [Download v2.3.0](https://github.com/PhyJason/TabProxy/releases/tag/v2.3.0)

### Look For Me

A Manifest V3 assistant for Chrome and Edge that adapts the tool discovery and invocation strategy from dsh-webmcp. It connects to the DeepSeek API and can query structured data through WebMCP tools exposed by a page.

In the sample catalog, running `search_catalog` with `Bridge` returned one match, `WebMCP Bridge Kit`.

[Source](https://github.com/PhyJason/look-for-me-) · [Query example](https://github.com/PhyJason/look-for-me-/blob/main/demo/webmcp-demo.html) · [Download v1.2.0](https://github.com/PhyJason/look-for-me-/releases/tag/v1.2.0)
