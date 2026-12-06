<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-hero-dark.png">
      <img src="assets/router-hero-light.png" alt="OlithmRouter — 统一 LLM API 中转站" width="100%">
    </picture>
  </a>

  <h1>OlithmRouter Connect</h1>

  <h3>一键把 OlithmRouter 中转接入 Codex、Claude Code、Claude Desktop、Gemini CLI、OpenCode、CodeBuddy 与 Kimi Code</h3>

  <p>免费的 Windows 桌面客户端。登录、选分组与模型、按「一键配置」——配置文件由 Connect 写好，原文件先备份，选择会记住。内置对话窗口，不用碰任何配置文件就能先测试中转。</p>

  <p>
    <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect"><img alt="官网" src="https://img.shields.io/badge/website-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
    <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest"><img alt="最新版本" src="https://img.shields.io/github/v/release/dirty1234dirty-dev/OLAPIConnect?style=flat-square&labelColor=0D1117"></a>
    <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest"><img alt="下载次数" src="https://img.shields.io/github/downloads/dirty1234dirty-dev/OLAPIConnect/total?style=flat-square&labelColor=0D1117"></a>
    <img alt="平台" src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4?style=flat-square&logo=windows&logoColor=white">
    <img alt="文件大小" src="https://img.shields.io/badge/download-17.5%20MB-2EA043?style=flat-square">
    <img alt="客户端价格" src="https://img.shields.io/badge/client-free-2EA043?style=flat-square">
  </p>

  <p><a href="README.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <b>简体中文</b></p>

  <p><a href="#download">下载</a> · <a href="#quick-start">快速开始</a> · <a href="#features">功能</a> · <a href="#groups-and-billing">价格</a> · <a href="#faq">常见问题</a> · <a href="https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect">文档</a></p>
</div>

## 为什么用 Connect？

Codex、Claude Code、Gemini CLI 与 OpenCode 各读一种配置格式：TOML、JSON、JSONC 与 `.env`。要把其中一个接到新的 API 中转站，得先找到正确的文件、看懂它的结构、记得备份，还不能弄坏原有的供应商。四个都做一遍，一个下午就过去了。

Connect 把这件事变成一颗按钮。它登录你的 OlithmRouter 账号，为你选的分组创建或复用密钥，然后只把「连接相关」的字段合并进各工具自己的配置文件——你原有的其他供应商、hooks、MCP 服务器与注释都保持原样。

- **一个程序、七个客户端** — Codex、Claude Code、Claude Desktop、Gemini CLI、OpenCode、CodeBuddy 与 Kimi Code。Connect 会检测你装了哪些，只配置你选的那一个。
- **一键配置** — 登录、选分组与模型、按下按钮。不用复制密钥、不用手改配置、不用自己写环境变量。
- **原有配置不会消失** — 每个文件在改动前都先备份，且只替换 Connect 负责的字段。
- **只列出真的能调用的模型** — 模型菜单由实时目录与你的分组生成，不是写死的清单，且每次启动都会重新拉取。
- **内置对话** — 在同一个窗口里先测模型、分组与余额，再决定要不要写入配置。
- **客户端免费，API 用多少付多少** — 程序本身不收费，只有经过中转站的用量要付钱。

## 界面

窗口分成三个部分，设置页就是首页。

| 页面 | 内容 |
| --- | --- |
| **接入**（首页） | 钱包余额；Codex、Claude Code、Claude Desktop、Gemini CLI、OpenCode、CodeBuddy、Kimi Code 各一张卡片，显示配置状态、分组菜单、模型菜单、**一键配置**，以及终端／桌面版启动按钮 |
| **对话** | 对中转站的流式对话、本机对话记录、停止按钮与三个起始提示 |
| **账号** | 用户名、余额与手动刷新、充值、管理 API 密钥、退出登录 |

## 下载与安装

<a id="download"></a>

### 系统要求

- **Windows 10 或 Windows 11，64 位**
- **Microsoft Edge WebView2 运行时** — Windows 11 与更新过的 Windows 10 已内置；若缺少，可从微软官网免费安装
- 约 **17 MB** 磁盘空间；免管理员权限、免 Python、免 Node.js
- AI 工具本身要另外安装。Connect 负责「配置」Codex、Claude Code、Gemini CLI 或 OpenCode，不会替你安装它们

### Windows

从 [Releases](https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest) 下载 `Olithm.exe`。它是单一免安装可执行文件：没有安装程序、没有常驻服务。放在哪里都行，直接运行。

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest/download/Olithm.exe"><img src="https://img.shields.io/badge/download-Olithm.exe%20v1.2.4-2EA043?style=for-the-badge&logo=windows&logoColor=white" alt="下载 Olithm.exe"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect"><img src="https://img.shields.io/badge/website-olithm.com-4F9DFF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="官网"></a>
</p>

### 校验下载

当前版本：**v1.2.4**，18,364,928 字节。运行前先比对哈希：

```powershell
Get-FileHash .\Olithm.exe -Algorithm SHA256
# 预期值：d8dd98ec4eed1fe93f5844beab32aaa640f5a44c0ce702ffea774bc372c3d40e
```

### 第一次启动

可执行文件没有代码签名，Windows SmartScreen 可能显示「Windows 已保护你的电脑」。请选 **更多信息 → 仍要运行**。接着用你的 olithm.com 账号密码登录即可——不需要自己创建或粘贴 API 密钥。

## 快速开始

1. **注册账号** — [olithm.com/login](https://olithm.com/login?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect)。
2. **充值钱包** — [olithm.com/wallet](https://olithm.com/wallet?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect)。以美元计价，最低 $5，无订阅、无有效期。
3. **下载 `Olithm.exe`** — 从 [Releases](https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest) 获取。
4. **登录 Connect** — 首页会显示你的余额。
5. **配置客户端** — 在 Codex、Claude Code、Gemini CLI 或 OpenCode 的卡片上选好分组与模型，按 **一键配置**。卡片会列出写入的文件与保留的备份。
6. **打开工具** — 按卡片上的 **终端** 或桌面版按钮，或重新打开终端后照常运行该客户端。
7. **（可选）先测试** — 打开 **对话**，选模型发一条消息；若回答能流式返回，说明中转与密钥都正常。

## 功能

<a id="features"></a>

### Connect 会写入什么

| 客户端 | 文件 | 协议 | 改了什么 |
| --- | --- | --- | --- |
| **Codex**（CLI＋桌面版） | `~/.codex/config.toml`、`~/.codex/auth.json` | OpenAI Responses | 供应商区块：中转 Base URL、模型与密钥 |
| **Claude Code**（CLI＋Claude 桌面版） | `~/.claude/settings.json`；若存在则一并写 `%APPDATA%\Claude\claude_desktop_config.json` | Anthropic Messages | `env` 区块：Base URL、验证令牌、各模型字段 |
| **Gemini CLI** | `~/.gemini/.env`、`~/.gemini/settings.json` | Gemini 原生 `v1beta` | Base URL 与 API 密钥 |
| **OpenCode**（CLI＋桌面版） | `~/.config/opencode/opencode.jsonc`（或 `.json`） | OpenAI 兼容 | `provider` 区块：Base URL、密钥与模型 |
| **Claude Desktop** | `%LOCALAPPDATA%\Claude-3p\configLibrary` 网关配置；两个 Claude 配置文件的 `deploymentMode` | Anthropic Messages | 3p 部署：网关地址、密钥与模型清单 |
| **CodeBuddy** | `~/.codebuddy/models.json`、`~/.codebuddy/settings.json` | OpenAI 兼容 | 自定义模型条目＋默认模型 |
| **Kimi Code** | `~/.kimi-code/config.toml` | OpenAI 兼容 | `providers.olithm`、`models` 与 `default_model` |

Codex、Claude Code、Gemini CLI 与 OpenCode 会指向**香港直连节点**（`http://103.219.192.34`）——中国内地延迟最低的入口；Claude Desktop、CodeBuddy 与 Kimi Code 走 TLS 端点 `https://hk.olithm.com`。两者是同一套中转，详见[不用客户端直接接 API](#manual-setup)。

### 一键配置，但不破坏原有配置

- **先备份，再合并。** 每个文件改写前都复制成 `<文件名>.olapi-bak-<时间戳>`，且只替换 Connect 负责的字段。其他供应商、MCP 服务器、hooks 与注释都会保留。
- **坏文件不会被写成半个文件。** 既有 JSON 若解析不了，Connect 会从空对象重新开始（备份已在磁盘上），而不是硬猜。
- **一个分组一把密钥，自动创建。** 登录后，Connect 会为你选的分组创建或复用名为 `OLAPI 一键接入` 的密钥，密钥不会跨分组混用。
- **Claude Code 正确映射。** Claude 的每个模型字段（Opus、Sonnet、Haiku、Fable 与小模型字段）都会指向中转站实际提供的模型；标题与摘要走便宜模型，长对话不会按旗舰价格计费。
- **Claude Desktop 是独立开关。** 桌面版不读 Claude Code 的配置文件：Connect 会把网关配置写进 Claude-3p 的 config library，并把 `deploymentMode` 设成 `3p`，这才是桌面版接受第三方网关的方式。
- **密钥不经过命令行。** 写配置的程序通过环境变量取得密钥，不会出现在参数列表，也不会被写进安装目录的任何文件。

### 分组与模型

- 分组菜单只显示你的账号能用的分组；模型菜单只显示该分组能调用的模型。
- 目录在每次启动时拉取，中转站新增或下架模型，客户端不用更新就看得到。
- 分组与模型的选择会按客户端分别记住，每个工具可以用不同的价格／稳定度组合。

### 内置对话

- 对同一套中转站流式回复，可随时停止。
- 对话存在你的电脑（最近 60 条）并列在侧栏，不会上传。
- 三个起始提示——写段代码、润色文字、解释 API 中转——也可以自由提问。
- 在写入任何配置文件之前，先确认余额、分组权限与模型可用性。

### 账号、密钥与余额

- 首页与账号页都会显示余额；充值到账有延迟时，可按刷新重新拉取。
- **充值**与**管理 API 密钥**会在浏览器打开控制台。
- 退出登录会清除会话；密码不会写入磁盘。

### 状态检测与启动

- 每张卡片按磁盘上的配置文件显示该客户端是否已配置。
- Connect 会在 `PATH` 找 CLI，也会找桌面版（Codex、Claude 是 Microsoft Store 套件，OpenCode 是安装路径）；只有真的装了才显示启动按钮，不给死按钮。
- 启动会开一个终端运行该客户端，或直接打开桌面版。

### 隐私与错误信息

- 凭证只在你的电脑与 olithm.com／香港节点之间流动，Connect 不会传给任何第三方。
- 中转站的错误会改写成白话信息（「余额不足，请先充值」「此密钥的分组不允许该模型」）。上游供应商名称、内部频道名与供应商链接不会出现在对话窗口。
- 请求记录、花费与逐笔明细都在你的[控制台](https://olithm.com/dashboard/overview?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect)。

## 分组与计费

<a id="groups-and-billing"></a>

| 分组 | 适合 | 说明 |
| --- | --- | --- |
| **低价渠道** | 日常写代码、高频调用 | 走批量渠道；该分组 24 小时可用率一直维持在 99% 以上 |
| **稳定渠道** | 精准写代码、正式环境 | 同一入口后面有多家部署与大厂；上游出问题会自动切换 |
| **福利分组** | 试用、非敏感任务 | **低至官方价 0.01 倍率起**，不保证可用率。**内容会提供给合作方训练模型——切勿提交敏感信息** |
| **企业方案** | 每周超过 10 亿 token 的团队 | 专属价格、上线评估、容量规划与一对一支持；[联系我们](https://www.olithm.com/support) |

费用 =（输入 token × 输入价 + 输出 token × 输出价 + 缓存 token × 缓存价）÷ 1,000,000 × 分组倍率。

福利分组**低至官方价 0.01 倍率起**；低价与稳定渠道的主流模型常见为官方价 **2–5 折**。[模型广场](https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect)可看各分组实时价格。

## 不用客户端，直接接 API

<a id="manual-setup"></a>

Connect 只是方便，不是必需。任何 OpenAI、Anthropic 或 Gemini 兼容的客户端都能直接使用中转站；macOS 与 Linux 用户走这条路。

| 协议 | Base URL | 用于 |
| --- | --- | --- |
| OpenAI | `https://hk.olithm.com/v1` | Codex、OpenClaw、OpenAI SDK 与兼容客户端 |
| Anthropic | `https://hk.olithm.com`（`/v1/messages`） | Claude Code 与原生 Anthropic 客户端 |
| Gemini | `https://hk.olithm.com/v1beta` | Gemini CLI、Google GenAI SDK |

```bash
# OpenAI 兼容（Windows PowerShell：$env:NAME="value"）
export OPENAI_BASE_URL="https://hk.olithm.com/v1"
export OPENAI_API_KEY="sk-..."

# Claude Code
export ANTHROPIC_BASE_URL="https://hk.olithm.com"
export ANTHROPIC_AUTH_TOKEN="sk-..."

# Gemini CLI
export GOOGLE_GEMINI_BASE_URL="https://hk.olithm.com/v1beta"
export GEMINI_API_KEY="sk-..."
```

OpenCode（`~/.config/opencode/opencode.json`）：

```json
{
  "provider": {
    "olithm": {
      "npm": "@ai-sdk/openai-compatible",
      "options": {
        "baseURL": "https://hk.olithm.com/v1",
        "apiKey": "sk-..."
      },
      "models": { "deepseek-v4.1-flash": {} }
    }
  }
}
```

OpenClaw 与 cc-switch 的接入说明在 [API 文档](https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect)。

## 常见问题

<a id="faq"></a>

<details>
<summary><strong>Connect 支持哪些工具？</strong></summary>

Codex（CLI 与桌面版）、Claude Code、Claude Desktop、Gemini CLI、OpenCode（CLI 与桌面版）、CodeBuddy 与 Kimi Code。每个工具在设置页都有自己的卡片，Connect 只会为它真的在你电脑上找到的工具显示启动按钮。
</details>

<details>
<summary><strong>需要 Python、Node.js 或编译器吗？</strong></summary>

不需要。`Olithm.exe` 是单一免安装可执行文件，所有组件都打包在里面；唯一用到的运行时是 Windows 11 与更新版 Windows 10 内置的 WebView2。
</details>

<details>
<summary><strong>Connect 会帮我安装 Codex 或 Claude Code 吗？</strong></summary>

不会。请先装好 AI 工具，再用 Connect 把它指向 OlithmRouter。Connect 配置既有的安装，不会下载或更新工具本身。
</details>

<details>
<summary><strong>会覆盖我原有的供应商与配置吗？</strong></summary>

不会。Connect 会把每个文件备份成 `<文件名>.olapi-bak-<时间戳>`，只合并它负责的字段。其他供应商、MCP 服务器、hooks 与注释都会留着。想回到原状，把备份文件还原即可。
</details>

<details>
<summary><strong>备份文件在哪里？</strong></summary>

就在被改动的文件旁边，例如 `~/.claude/settings.json.olapi-bak-20261206-211500`。设置卡片会列出上一次运行写入的文件与备份。
</details>

<details>
<summary><strong>客户端要钱吗？</strong></summary>

不用。Connect 免费，只有你账号上的 API 用量要付费，以美元计价、无订阅。
</details>

<details>
<summary><strong>为什么 Windows 会弹警告？</strong></summary>

可执行文件没有代码签名，SmartScreen 会把所有新的未签程序当成未知。请先比对上面的 SHA-256，再选 **更多信息 → 仍要运行**。写配置的程序（`apply_config.ps1`）内容可直接阅读，也不会要求管理员权限。
</details>

<details>
<summary><strong>macOS 或 Linux 能用吗？</strong></summary>

目前不行，客户端只支持 Windows。macOS 或 Linux 请直接接 API，见[不用客户端直接接 API](#manual-setup)。
</details>

<details>
<summary><strong>我的数据会被用来训练吗？</strong></summary>

低价与稳定渠道不会：提示与结果只用于路由、计量、计费、防滥用与客服，不用于训练、也不出售。福利分组是例外——内容会提供给合作方训练模型，请勿在该分组提交敏感信息。
</details>

<details>
<summary><strong>余额用完会怎样？</strong></summary>

请求会在上游之前被挡下，不会把余额扣成负数。到控制台充值即可；充值到账可能有一点延迟，客户端的余额旁有刷新按钮。
</details>

<!-- community:start -->
## 贡献者与社区

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/OLAPIConnect&max=100&columns=14" alt="OlithmRouter Connect 贡献者" />
  </a>
</p>

[完整贡献者名单](https://github.com/dirty1234dirty-dev/OLAPIConnect/graphs/contributors) · [系列贡献者墙](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

本仓库是文档与下载镜像；源码与可执行文件依产品授权条款提供。

- [参与贡献](CONTRIBUTING.md)：问题反馈、文档修正、示例与 pull request
- [行为准则](CODE_OF_CONDUCT.md)：保持讨论专业、友善
- [安全政策](SECURITY.md)：漏洞请私下报告，不要开公开 issue
- [支持与赞助](SUPPORT.md)：获取帮助、洽谈合作、赞助项目
- [讨论区](https://github.com/dirty1234dirty-dev/OLAPIConnect/discussions)：提问、分享用法、对路线图投票

如果这个项目替你省下时间，欢迎点个星、分享给需要的人，或通过 [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) 或 [olithm.com/me](https://www.olithm.com/me) 支持维护（充值额度可直接在中转站使用，视同赞助）。
<!-- community:end -->

## Star 增长

<p align="center">
  <a href="https://star-history.com/#dirty1234dirty-dev/OLAPIConnect&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=dirty1234dirty-dev/OLAPIConnect&type=Date&theme=dark">
      <img src="https://api.star-history.com/svg?repos=dirty1234dirty-dev/OLAPIConnect&type=Date" alt="OLAPIConnect 的 Star 增长" width="600">
    </picture>
  </a>
</p>

---

<div align="center">
  <sub>OlithmRouter Connect 由 <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect">OLITHM</a> 打造。如果它替你省下时间，欢迎点个星。</sub>
</div>

<details>
<summary>🔎 关键词 / Keywords：LLM API 中转站客户端 · 一键配置 Codex / Claude Code / Gemini CLI（点开展开）</summary>

**简中**：API 中转站客户端、一键配置、Codex 配置工具、Claude Code 设置、Gemini CLI 设置、OpenCode 设置、便宜 API、API 网关、免翻墙、国内直连、Windows 桌面客户端

**English**: llm api gateway client · one-click setup · codex config tool · claude code setup · gemini cli config · opencode config · cheap llm api · openai compatible · anthropic compatible · gemini compatible · windows desktop client · no-vpn china access

</details>