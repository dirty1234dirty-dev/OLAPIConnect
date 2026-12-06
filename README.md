<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-hero-dark.png">
      <img src="assets/router-hero-light.png" alt="OlithmRouter — unified LLM API gateway" width="100%">
    </picture>
  </a>

  <h1>OlithmRouter Connect</h1>

  <h3>One-click setup for the OlithmRouter gateway in Codex, Claude Code, Claude Desktop, Gemini CLI, OpenCode, CodeBuddy and Kimi Code</h3>

  <p>A free Windows desktop client. Sign in, pick a group and a model, press <b>One-click configure</b> — Connect writes the config files, backs up what was there, and remembers your choices. A built-in chat lets you test the gateway before touching any config.</p>

  <p>
    <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect"><img alt="Website" src="https://img.shields.io/badge/website-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
    <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/dirty1234dirty-dev/OLAPIConnect?style=flat-square&labelColor=0D1117"></a>
    <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest"><img alt="Downloads" src="https://img.shields.io/github/downloads/dirty1234dirty-dev/OLAPIConnect/total?style=flat-square&labelColor=0D1117"></a>
    <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4?style=flat-square&logo=windows&logoColor=white">
    <img alt="Size" src="https://img.shields.io/badge/download-17.5%20MB-2EA043?style=flat-square">
    <img alt="Client price" src="https://img.shields.io/badge/client-free-2EA043?style=flat-square">
  </p>

  <p><b>English</b> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.zh-CN.md">简体中文</a></p>

  <p><a href="#download">Download</a> · <a href="#quick-start">Quick Start</a> · <a href="#features">Features</a> · <a href="#groups-and-billing">Pricing</a> · <a href="#faq">FAQ</a> · <a href="https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect">Docs</a></p>
</div>

## Why Connect?

Codex, Claude Code, Gemini CLI and OpenCode each read a different config format — TOML, JSON, JSONC and `.env`. Pointing one of them at a new API gateway means finding the right file, learning its schema, keeping a backup, and not breaking the providers you already had. Do it four times and it is an afternoon.

Connect turns that into one button. It signs in to your OlithmRouter account, creates or reuses an API key for the group you pick, and merges only the connection fields into the file each tool expects — your other providers, hooks, MCP servers and comments stay as they are.

- **One app, seven clients** — Codex, Claude Code, Claude Desktop, Gemini CLI, OpenCode, CodeBuddy and Kimi Code. Connect detects which ones you have and configures the ones you choose.
- **One-click configure** — sign in, pick a group and a model, press the button. No key copying, no manual edits, no environment variables to hand-write.
- **Your setup survives** — every file is backed up before it is touched, and only the fields Connect owns are replaced.
- **Models you can actually call** — the picker is built from the live catalog and your group, not from a hard-coded list, and it refreshes on every launch.
- **Chat built in** — test a model, a group and your balance in the same window before you configure anything.
- **Free client, pay-as-you-go API** — the app costs nothing; you only pay for what you send through the gateway.

## Interface

The window has three parts, and the setup page is the home screen.

| Pane | What is there |
| --- | --- |
| **Setup** (home) | Your balance, one card per client (Codex, Claude Code, Claude Desktop, Gemini CLI, OpenCode, CodeBuddy, Kimi Code), each with a configuration status, a group picker, a model picker, **One-click configure**, and launch buttons for the terminal or the desktop app |
| **Chat** | A streaming conversation against the gateway, a local conversation list, a stop button, and three starter prompts |
| **Account** | Username, balance with a manual refresh, top-up, API-key management and sign-out |

## Download & installation

<a id="download"></a>

### System requirements

- **Windows 10 or Windows 11, 64-bit**
- **Microsoft Edge WebView2 Runtime** — already present on Windows 11 and current Windows 10; if it is missing, install the free runtime from Microsoft
- About **17 MB** of disk space; no administrator rights, no Python, no Node.js
- The AI tools themselves are installed separately. Connect configures Codex, Claude Code, Gemini CLI or OpenCode — it does not install them

### Windows

Download `Olithm.exe` from [Releases](https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest). It is a single portable executable: no installer and no background service. Put it wherever you like and run it.

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest/download/Olithm.exe"><img src="https://img.shields.io/badge/download-Olithm.exe%20v1.2.4-2EA043?style=for-the-badge&logo=windows&logoColor=white" alt="Download Olithm.exe"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect"><img src="https://img.shields.io/badge/website-olithm.com-4F9DFF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"></a>
</p>

### Verify your download

Current release: **v1.2.4**, 18,364,928 bytes. Compare the hash before you run it:

```powershell
Get-FileHash .\Olithm.exe -Algorithm SHA256
# expected: d8dd98ec4eed1fe93f5844beab32aaa640f5a44c0ce702ffea774bc372c3d40e
```

### First launch

The executable is not code-signed, so Windows SmartScreen may show **“Windows protected your PC”**. Choose **More info → Run anyway**. Then sign in with your olithm.com username and password — you do not need to create or paste an API key by hand.

## Quick start

1. **Create an account** — [olithm.com/login](https://olithm.com/login?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect).
2. **Top up your wallet** — [olithm.com/wallet](https://olithm.com/wallet?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect). Billed in USD, from $5, no subscription and no expiry.
3. **Download `Olithm.exe`** from [Releases](https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest).
4. **Sign in** to Connect. Your balance appears on the home screen.
5. **Configure a client** — on the card for Codex, Claude Code, Gemini CLI or OpenCode, choose a group and a model, then press **One-click configure**. The card shows the files it wrote and the backups it kept.
6. **Open the tool** — use the **Terminal** or desktop-app button on the card, or restart your terminal and run the client as usual.
7. **Optional: test first** — open **Chat**, pick a model and send a message. If the answer streams back, the gateway and your key are working.

## Features

<a id="features"></a>

### What Connect writes

| Client | Files | Protocol | What is changed |
| --- | --- | --- | --- |
| **Codex** (CLI + desktop app) | `~/.codex/config.toml`, `~/.codex/auth.json` | OpenAI Responses | Provider block with the gateway Base URL, model and key |
| **Claude Code** (CLI + Claude desktop app) | `~/.claude/settings.json`; `%APPDATA%\Claude\claude_desktop_config.json` when that file exists | Anthropic Messages | `env` block: Base URL, auth token, model slots |
| **Gemini CLI** | `~/.gemini/.env`, `~/.gemini/settings.json` | Gemini native `v1beta` | Base URL and API key |
| **OpenCode** (CLI + desktop app) | `~/.config/opencode/opencode.jsonc` (or `.json`) | OpenAI-compatible | `provider` block with Base URL, key and model |
| **Claude Desktop** | `%LOCALAPPDATA%\Claude-3p\configLibrary` gateway profile; `deploymentMode` in both Claude config files | Anthropic Messages | 3p deployment: gateway URL, key and model list |
| **CodeBuddy** | `~/.codebuddy/models.json`, `~/.codebuddy/settings.json` | OpenAI-compatible | Custom model entry plus the default model |
| **Kimi Code** | `~/.kimi-code/config.toml` | OpenAI-compatible | `providers.olithm`, `models` and `default_model` |

Codex, Claude Code, Gemini CLI and OpenCode are pointed at the **Hong Kong direct node** (`http://103.219.192.34`), the lowest-latency entry point from mainland China. Claude Desktop, CodeBuddy and Kimi Code use the TLS endpoint `https://hk.olithm.com`; both serve the same gateway — see [Using the API without the client](#manual-setup).

### One-click configuration that keeps your setup

- **Backup first, then merge.** Every file is copied to `<name>.olapi-bak-<timestamp>` before it is rewritten, and Connect only replaces the fields it owns. Other providers, MCP servers, hooks and comments are preserved.
- **A bad file cannot become a half-written file.** If an existing JSON file cannot be parsed, Connect starts from an empty object — with the backup already on disk — instead of guessing.
- **One key per group, created for you.** After sign-in, Connect creates or reuses a key named `OLAPI 一键接入` for the group you selected, so keys never mix across groups.
- **Claude Code is mapped properly.** Every Claude model slot (Opus, Sonnet, Haiku, Fable and the small/fast slot) is pointed at a model the gateway actually serves, and titles/summaries use a cheap model so a long session is not billed at frontier prices.
- **Claude Desktop is a separate switch.** The desktop app does not read Claude Code's files: Connect writes a gateway profile into the Claude-3p config library and sets `deploymentMode` to `3p`, which is how the app expects a third-party gateway.
- **The key never touches the command line.** The config writer receives it through an environment variable, never as an argument and never as a file in the install directory.

### Groups and models

- The group picker only shows groups your account can use; the model picker only shows models that group can call.
- The catalog is fetched at launch, so a model added or retired on the gateway shows up without updating the client.
- Group and model choices are remembered per client, so each tool can use a different trade-off of price and stability.

### Built-in chat

- Streaming replies from the same gateway, with a stop button.
- Conversations are kept on your PC (the latest 60) and listed in the sidebar; they are never uploaded.
- Three starter prompts — write code, polish text, explain the relay — plus free-form questions.
- Useful for checking balance, group permissions and model availability before configuring a single file.

### Account, keys and balance

- Balance is shown on the home and account pages; a refresh button re-reads it after a top-up.
- **Top up** and **Manage API keys** open the console in your browser.
- Signing out clears the session; no password is written to disk.

### Status detection and launching

- Each card shows whether that client is already configured, based on the config files on disk.
- Connect finds CLIs on `PATH` and desktop apps (the Microsoft Store package for Codex and Claude, the install path for OpenCode), and shows a launch button only when the tool is actually installed — no dead buttons.
- Launching opens a terminal with the client, or starts the desktop app directly.

### Privacy and error messages

- Credentials travel only between your PC and olithm.com / the Hong Kong node. Connect does not send them to any third party.
- Gateway errors are rewritten into plain messages (“balance is low, top up first”, “this model is not available in your group”). Upstream vendor names, internal channel names and provider links are never shown in the chat window.
- Request logs, spend and per-request detail live in your [console](https://olithm.com/dashboard/overview?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect).

## Groups and billing

<a id="groups-and-billing"></a>

| Group | Best for | Notes |
| --- | --- | --- |
| **Low-price channel** | Everyday coding and high-volume calls | Runs on bulk channels; the group's 24-hour availability has stayed above 99% |
| **Stable channel** | Precision coding and production | Several deployments and large vendors behind one endpoint; switches automatically when an upstream has problems |
| **Welfare groups** | Trials and non-sensitive tasks | **From 0.01× the official price**, with no availability guarantee. **Content is provided to partners for model training — never submit sensitive information** |
| **Enterprise plan** | Teams above 1 billion tokens per week | Dedicated pricing, onboarding, capacity planning and 1:1 support; [contact us](https://www.olithm.com/support) |

Cost = (input tokens × input price + output tokens × output price + cached tokens × cache price) ÷ 1,000,000 × group multiplier.

Welfare groups go **from 0.01× the official price**. Mainstream models on the low-price and stable channels commonly cost **20–50%** of the official price. The [model catalog](https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect) shows live prices per group.

## Using the API without the client

<a id="manual-setup"></a>

Connect is a convenience, not a requirement. Any OpenAI-, Anthropic- or Gemini-compatible client can use the gateway directly; macOS and Linux users take this route.

| Protocol | Base URL | For |
| --- | --- | --- |
| OpenAI | `https://hk.olithm.com/v1` | Codex, OpenClaw, OpenAI SDKs and compatible clients |
| Anthropic | `https://hk.olithm.com` (`/v1/messages`) | Claude Code and native Anthropic clients |
| Gemini | `https://hk.olithm.com/v1beta` | Gemini CLI, Google GenAI SDK |

```bash
# OpenAI-compatible (Windows PowerShell: $env:NAME="value")
export OPENAI_BASE_URL="https://hk.olithm.com/v1"
export OPENAI_API_KEY="sk-..."

# Claude Code
export ANTHROPIC_BASE_URL="https://hk.olithm.com"
export ANTHROPIC_AUTH_TOKEN="sk-..."

# Gemini CLI
export GOOGLE_GEMINI_BASE_URL="https://hk.olithm.com/v1beta"
export GEMINI_API_KEY="sk-..."
```

OpenCode (`~/.config/opencode/opencode.json`):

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

More setup guides for OpenClaw and cc-switch are in the [API docs](https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect).

## FAQ

<a id="faq"></a>

<details>
<summary><strong>Which tools does Connect support?</strong></summary>

Codex (CLI and desktop app), Claude Code, Claude Desktop, Gemini CLI, OpenCode (CLI and desktop app), CodeBuddy and Kimi Code. Each has its own card on the setup page, and Connect only shows launch buttons for tools it actually finds on your machine.
</details>

<details>
<summary><strong>Do I need Python, Node.js or a compiler?</strong></summary>

No. `Olithm.exe` is a single portable executable with everything bundled. The only runtime it uses is the WebView2 runtime that ships with Windows 11 and current Windows 10.
</details>

<details>
<summary><strong>Does Connect install Codex or Claude Code for me?</strong></summary>

No. Install the AI tool first, then use Connect to point it at OlithmRouter. Connect configures an existing installation; it does not download or update the tools themselves.
</details>

<details>
<summary><strong>Will it overwrite my existing providers and settings?</strong></summary>

No. Connect backs up each file to `<name>.olapi-bak-<timestamp>` and merges only the fields it owns. Your other providers, MCP servers, hooks and comments remain. If you want to start over, restore the backup file.
</details>

<details>
<summary><strong>Where are the backups?</strong></summary>

Next to the file that was changed — for example `~/.claude/settings.json.olapi-bak-20261206-211500`. The setup card lists the files and backups from the last run.
</details>

<details>
<summary><strong>Is the client paid?</strong></summary>

No. Connect is free. You pay only for API usage on your OlithmRouter account, billed in USD with no subscription.
</details>

<details>
<summary><strong>Why does Windows SmartScreen warn me?</strong></summary>

The executable is not code-signed. SmartScreen treats every new unsigned binary as unknown. Verify the SHA-256 above, then choose **More info → Run anyway**. The full source of the config writer (`apply_config.ps1`) is readable, and no admin rights are requested.
</details>

<details>
<summary><strong>Does it run on macOS or Linux?</strong></summary>

Not yet; the client is Windows-only. On macOS or Linux, use the API directly — see [Using the API without the client](#manual-setup).
</details>

<details>
<summary><strong>Is my data used for training?</strong></summary>

Not on the low-price and stable channels: prompts and results are used only for routing, metering, billing, abuse prevention and support, and are neither used for training nor sold. Welfare groups are the exception — their content is provided to partners for model training, so never submit sensitive information there.
</details>

<details>
<summary><strong>What happens when my balance runs out?</strong></summary>

Requests are rejected before they reach an upstream, so you are never charged into a negative balance. Top up in the console; the client's balance display has a refresh button because a top-up can take a moment to appear.
</details>

<!-- community:start -->
## Contributors and community
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/OLAPIConnect&max=100&columns=14" alt="OlithmRouter Connect contributors" />
  </a>
</p>

[Full contributor list](https://github.com/dirty1234dirty-dev/OLAPIConnect/graphs/contributors) · [Series contributors wall](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

This repository is a documentation and download mirror; source code and binaries are governed by the product license.

- [Contributing](CONTRIBUTING.md): bug reports, documentation fixes, examples and pull requests
- [Code of Conduct](CODE_OF_CONDUCT.md): keep discussions professional and welcoming
- [Security policy](SECURITY.md): report vulnerabilities privately, never in a public issue
- [Support and sponsorship](SUPPORT.md): get help, discuss partnerships, sponsor the project
- [Discussions](https://github.com/dirty1234dirty-dev/OLAPIConnect/discussions): ask questions, share usage, vote on the roadmap

If this project saves you time, star it, share it with someone who needs it, or support maintenance through [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) or [olithm.com/me](https://www.olithm.com/me) (credit top-ups are usable through the OlithmRouter relay and count as sponsorship).
<!-- community:end -->

## Star history

<p align="center">
  <a href="https://star-history.com/#dirty1234dirty-dev/OLAPIConnect&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=dirty1234dirty-dev/OLAPIConnect&type=Date&theme=dark">
      <img src="https://api.star-history.com/svg?repos=dirty1234dirty-dev/OLAPIConnect&type=Date" alt="Star history of OLAPIConnect" width="600">
    </picture>
  </a>
</p>

---

<div align="center">
  <sub>OlithmRouter Connect is built by <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect">OLITHM</a>. If it saves you time, a star is appreciated.</sub>
</div>

<details>
<summary>🔎 關鍵詞 / Keywords: LLM API gateway client · one-click Codex / Claude Code / Gemini CLI setup (click to expand)</summary>

**English**: llm api gateway client · one-click setup · codex config tool · claude code setup · gemini cli config · opencode config · cheap llm api · openai compatible · anthropic compatible · gemini compatible · windows desktop client · no-vpn china access

**繁中**: API 中轉站客戶端、一鍵配置、Codex 配置工具、Claude Code 設定、Gemini CLI 設定、OpenCode 設定、便宜 API、API 網關、免翻牆、國內直連、Windows 桌面客戶端

</details>