<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-hero-dark.png">
      <img src="assets/router-hero-light.png" alt="OlithmRouter — unified LLM API gateway" width="100%">
    </picture>
  </a>

  <h1>OlithmRouter Connect</h1>

  <p>
    <b>One-click setup for OlithmRouter in Codex · Claude Code · Gemini CLI · OpenCode</b><br>
    A Windows desktop client: no manual config edits, no copying keys, no proxy setup.
  </p>

  <p>
    <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect"><img alt="Website" src="https://img.shields.io/badge/website-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
    <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/dirty1234dirty-dev/OLAPIConnect?style=flat-square&labelColor=0D1117"></a>
    <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest"><img alt="Downloads" src="https://img.shields.io/github/downloads/dirty1234dirty-dev/OLAPIConnect/total?style=flat-square&labelColor=0D1117"></a>
    <img alt="Platform" src="https://img.shields.io/badge/platform-Windows-0078D4?style=flat-square&logo=windows&logoColor=white">
    <img alt="Cost" src="https://img.shields.io/badge/client-free-2EA043?style=flat-square">
  </p>

  <p><b>English</b> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.zh-CN.md">简体中文</a></p>
</div>

## What OlithmRouter is

**[OlithmRouter](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect)** is our own **unified LLM API gateway**: **one API key, one Base URL**. A single domain speaks three protocols natively and serves GPT, Claude, Gemini, Grok, DeepSeek, GLM, Kimi, MiniMax, and more, plus image and speech models. Welfare groups go from **0.01×** the official price; mainstream models on the low-price and stable channels commonly cost 20–50% of official.

| Highlight | What it means |
| --- | --- |
| **Three protocols, one entry point** | OpenAI `/v1`, Anthropic `/v1/messages`, and Gemini `/v1beta` on a single domain; the gateway translates between them |
| **Change one line of Base URL** | 100% protocol-compatible; your existing SDKs and clients stay untouched |
| **99%+ availability on stable groups** | Multiple providers rotate as backup; failover triggers only on real upstream errors (disconnects, error responses, total timeouts). A slow first token is not a reason to switch, so long context is never thrown away |
| **Models are never downgraded** | Requests reach verified upstreams directly; models are never silently swapped |
| **Privacy protection** | API keys, private key blocks, email addresses, phone numbers, bank cards, ID numbers, and IPs are replaced with placeholders before reaching the upstream and restored in the reply |
| **Transparent billing** | Cache hits are billed at the cache price; unit price, group multiplier, and actual charge are itemised in the usage log and exportable as CSV |
| **Low-price and stable channels** | Welfare groups go from **0.01×** the official price; low-price groups run on bulk channels and stable groups sit behind several vendors, with mainstream models commonly costing 20–50% of the official price. See the [model catalog](https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect) for live prices |
| **Pay as you go** | Billed in USD with no minimum spend, no monthly fee, and a balance that never expires; Alipay / WeChat Pay / crypto / Pay by Card |
| **Global network** | Cloudflare edge nodes plus a Hong Kong node: direct access from mainland China, with low latency in Taiwan, Hong Kong, and overseas |

## Why use Connect

OlithmRouter works without this client; you can set two environment variables or edit one config file by hand. Connect turns that step into a single button: sign in, choose a group and a model, press **One-click configure**, and the settings are written for you. Existing settings are backed up first and then merged, so your other providers are never overwritten.

| Client | Configuration written | Protocol |
|---|---|---|
| Codex | `~/.codex/config.toml` + `auth.json` | OpenAI Responses |
| Claude Code | `~/.claude/settings.json` | Anthropic Messages |
| Gemini CLI | `~/.gemini/.env` + `settings.json` | Gemini native `v1beta` |
| OpenCode | `~/.config/opencode/opencode.jsonc` | OpenAI-compatible |

## Quick start

1. **Register** — create an account at [olithm.com](https://olithm.com/login?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect).
2. **Top up** — open the [wallet](https://olithm.com/wallet?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect) (billed in USD, no minimum spend, balance never expires; Alipay / WeChat Pay / crypto / Pay by Card).
3. **Download Connect** — get `Olithm.exe` from [Releases](https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest). It is a single portable executable; Python is not required.
4. **Configure** — enter a card key or sign in, choose a group and a model, then press **One-click configure**.
5. Open Codex / Claude Code / Gemini CLI / OpenCode and start using the gateway. Usage is metered, and every request can be inspected in the [console](https://olithm.com/dashboard/overview?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect).

## Manual setup without the client

Point the Base URL at OlithmRouter, add your API key, and leave everything else as it is:

| Protocol | Base URL | For |
|---|---|---|
| OpenAI | `https://hk.olithm.com/v1` | Codex, OpenClaw, OpenAI SDKs, and compatible clients |
| Anthropic | `https://hk.olithm.com` (`/v1/messages`) | Claude Code and other native Anthropic clients |
| Gemini | `https://hk.olithm.com/v1beta` | Gemini CLI, Google GenAI SDK |

```bash
<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/dirty1234dirty-dev/OLAPIConnect?style=flat-square"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://www.olithm.com/me"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

# OpenAI-compatible (macOS / Linux; on Windows PowerShell use $env:NAME="value")
export OPENAI_BASE_URL="https://hk.olithm.com/v1"
export OPENAI_API_KEY="sk-..."

# Claude Code
export ANTHROPIC_BASE_URL="https://hk.olithm.com"
export ANTHROPIC_AUTH_TOKEN="sk-..."

# Gemini CLI (native /v1beta)
export GOOGLE_GEMINI_BASE_URL="https://hk.olithm.com/v1beta"
export GEMINI_API_KEY="sk-..."
```

OpenCode (`~/.config/opencode/opencode.json`):

```json
{
  "provider": {
    "olapi": {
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

More languages and guides for OpenClaw and CC-Switch are in the [API docs](https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect).

## Groups and billing

| Group | Best for | Notes |
|---|---|---|
| **Low-price channel** | Everyday coding and high-volume calls | Inexpensive because it runs on bulk channels; the low-price group's 24-hour availability has stayed above 99% |
| **Stable channel** | Precision coding and production | Backed by several third-party deployments and large vendors; switches automatically when the official API has problems |
| **Welfare groups** | Trials and non-sensitive tasks | **From 0.01× the official price**, with no availability guarantee. **Content is provided to partners for model training, so never submit sensitive information** |
| **Enterprise plan** | Teams above 1 billion tokens per week | Dedicated pricing, onboarding assessment, capacity planning, and 1-on-1 support; [contact us](https://www.olithm.com/support) |

Cost = (input tokens × input price + output tokens × output price + cached tokens × cache price) ÷ 1,000,000 × group multiplier. Welfare groups go **from 0.01× the official price**; mainstream models on the low-price and stable channels commonly cost 20–50% of the official price, and the [model catalog](https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect) shows live prices.

## FAQ

- **Does credit expire?** No. Top up whenever you like and use it whenever you like; there is no subscription or monthly fee.
- **Is my data used for training?** Not on the low-price and stable channels: prompts and results are used only for routing, metering, billing, abuse prevention, and support. They are not used for training and are not sold. Welfare groups are the exception, so never submit sensitive information there.
- **Does a slow first token trigger a switch?** No. The gateway switches to the next provider only when the upstream really returns an error (disconnect, error response, or total timeout).
- **Can I get a refund after topping up?** Refunds are not supported; top up according to your expected usage. Contact support if a charge looks wrong.
- **Is my key safe?** Keys stay on your computer and on the OlithmRouter servers; this client never sends them to a third party. Keep keys in environment variables or a secrets manager, never in front-end code or Git.

## Download

Get `Olithm.exe` from [Releases](https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest): a single portable executable, no installation, no Python. The client itself is free.

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest/download/Olithm.exe"><img src="https://img.shields.io/badge/download-Olithm.exe-2EA043?style=for-the-badge&logo=windows&logoColor=white" alt="Download Olithm.exe"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect"><img src="https://img.shields.io/badge/website-olithm.com-4F9DFF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect"><img src="https://img.shields.io/badge/models-live%20pricing-2EA043?style=for-the-badge" alt="Model catalog"></a>
</p>

## Contact

- Website: [olithm.com](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect)
- Support (replies within 72 hours): [www.olithm.com/support](https://www.olithm.com/support)
- Referral cashback: [www.olithm.com/invite](https://www.olithm.com/invite)
- QQ 3021143916 · WeChat wxid_008nf87dt6qt22 · Discord rtu70#7073 · LINE zhangkai97

---

<div align="center">
  <sub>OlithmRouter Connect is built by <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect">OLITHM</a>. If it saves you time, a star is appreciated.</sub>
</div>

---

<!-- community:start -->
## Contributors and community

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/OLAPIConnect&max=100&columns=14" alt="OlithmRouter Connect contributors" />
  </a>
</p>

[Full contributor list](https://github.com/dirty1234dirty-dev/OLAPIConnect/graphs/contributors) · [Series contributors wall](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

This repository is a documentation and download mirror; source code and binaries are governed by the product license.

- [Contributing](CONTRIBUTING.md): bug reports, documentation fixes, examples, and pull requests
- [Code of Conduct](CODE_OF_CONDUCT.md): keep discussions professional and welcoming
- [Security policy](SECURITY.md): report vulnerabilities privately, never in a public issue
- [Support and sponsorship](SUPPORT.md): get help, discuss partnerships, sponsor the project
- [Discussions](https://github.com/dirty1234dirty-dev/OLAPIConnect/discussions): ask questions, share usage, vote on the roadmap

If this project saves you time, star it, share it with someone who needs it, or support maintenance through [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) or [olithm.com/me](https://www.olithm.com/me) (credit top-ups are usable through the OlithmRouter relay and count as sponsorship).
<!-- community:end -->

<details>
<summary>🔎 關鍵詞 / Keywords：LLM API 中轉站客戶端 · 一鍵配置 Codex / Claude Code / Gemini CLI（點開展開）</summary>

**繁中**：API 中轉站客戶端、一鍵配置、Codex 配置工具、Claude Code 配置工具、Gemini CLI 配置工具、OpenCode 配置、便宜 API、API 網關客戶端、免翻牆、國內直連、兩岸線路優化

**English**: llm api gateway client · one-click setup · codex config tool · claude code config · gemini cli config · opencode config · cheap llm api · openai compatible · claude code proxy · codex proxy · no-vpn china access

</details>
