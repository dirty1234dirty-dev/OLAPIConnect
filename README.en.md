<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-OLAPIConnect-0D1117?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://olithm.com/"><img alt="Website" src="https://img.shields.io/badge/website-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest"><img alt="Download" src="https://img.shields.io/badge/download-Releases-2EA043?style=flat-square&logo=github&logoColor=white"></a>
  <img alt="Windows" src="https://img.shields.io/badge/platform-Windows-0078D4?style=flat-square&logo=windows&logoColor=white">
  <img alt="Free client" src="https://img.shields.io/badge/client-free-10B981?style=flat-square">
</p>

<p align="center"><b>English</b> · <a href="README.md">繁體中文</a></p>

# OlithmRouter Connect (formerly OLAPI Connect)

**One-click connection between [OlithmRouter](https://olithm.com/) and the AI tools on your desktop.** No manual config editing, no copying keys, no proxy setup.

OlithmRouter Connect is the official Windows desktop client for the OlithmRouter AI gateway. It writes the provider configuration for Codex, Claude Code, Gemini CLI, and OpenCode, then leaves your other providers untouched. Existing settings are backed up before anything is merged.

## Highlights

- **Low cost** — access from as low as 10% of official model prices; cache hits are billed at the cache price.
- **Stable routing** — 99%+ availability on stable groups; failover happens only when the upstream provider actually fails.
- **Three protocols, one entry point** — OpenAI, Anthropic, and Gemini.
- **Global network** — Cloudflare edge routing for direct access in mainland China and low latency in Taiwan, Hong Kong, and overseas.
- **One-click setup** — the settings page is the home page: sign in, choose a group and model, and configure.

## Supported clients

| Client | Configuration written | Protocol |
|---|---|---|
| Codex | `~/.codex/config.toml` + `auth.json` | OpenAI Responses |
| Claude Code | `~/.claude/settings.json` | Anthropic Messages |
| Gemini CLI | `~/.gemini/.env` + `settings.json` | Gemini native `v1beta` |
| OpenCode | `~/.config/opencode/opencode.jsonc` | OpenAI-compatible |

## Quick start

1. Register and top up at [olithm.com](https://olithm.com/). Multiple payment methods are supported.
2. Choose a group and model in the [model catalog](https://olithm.com/models) — GPT, Claude, Gemini, DeepSeek, GLM, Kimi, and others.
3. Download the client from [Releases](https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest), then enter a card key or sign in.
4. Press **One-click configure**, open Codex / Claude Code / Gemini CLI / OpenCode, and start using the gateway. Billing is metered and itemised.

## Download

Download `OLAPIConnect.exe` from [Releases](https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest). It is a single portable executable; Python is not required.

## Notes

- API keys stay on your computer and the OlithmRouter servers; they are not sent to a third party by this client.
- The client backs up existing settings before merging its provider entry. Other providers are not overwritten.
- The desktop client is free to use. Product terms and card-key licensing are handled on the official platform.
- Support: [www.olithm.com/support](https://www.olithm.com/support).
- Product home: [olithm.com](https://olithm.com/).
