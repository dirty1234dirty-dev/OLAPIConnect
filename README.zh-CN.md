<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-hero-dark.png">
      <img src="assets/router-hero-light.png" alt="OlithmRouter — 统一 LLM API 中转站" width="100%">
    </picture>
  </a>

  <h1>OlithmRouter Connect</h1>

  <p>
    <b>一键把 OlithmRouter 接入 Codex · Claude Code · Gemini CLI · OpenCode</b><br>
    Windows 桌面客户端，免手动改设置档、免拷贝密钥、免翻墙设置。
  </p>

  <p>
    <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect"><img alt="官网" src="https://img.shields.io/badge/%E5%AE%98%E7%B6%B2-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
    <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest"><img alt="最新版本" src="https://img.shields.io/github/v/release/dirty1234dirty-dev/OLAPIConnect?style=flat-square&labelColor=0D1117"></a>
    <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest"><img alt="下载次数" src="https://img.shields.io/github/downloads/dirty1234dirty-dev/OLAPIConnect/total?style=flat-square&labelColor=0D1117"></a>
    <img alt="平台" src="https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Windows-0078D4?style=flat-square&logo=windows&logoColor=white">
    <img alt="费用" src="https://img.shields.io/badge/%E5%AE%A2%E6%88%B6%E7%AB%AF-%E5%85%8D%E8%B2%BB-2EA043?style=flat-square">
  </p>

  <p><a href="README.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <b>简体中文</b></p>
</div>

## OlithmRouter 是什么

**[OlithmRouter](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect)** 是 OLITHM 自营的**统一 LLM API 中转站**：**一个 API Key、一个 Base URL**，同一个域名原生支持三种协议，接入 GPT、Claude、Gemini、Grok、DeepSeek、GLM、Kimi、MiniMax 等模型，以及生图与语音模型。福利分组**低至官方价 0.01 倍率起**；低价与稳定渠道的主流模型常见为官方价 2–5 折。 

| 特点 | 说明 |
| --- | --- |
| **三协议，一个入口** | OpenAI `/v1`、Anthropic `/v1/messages`、Gemini `/v1beta` 在同一个域名上，网关自动互转 |
| **只改一行 Base URL** | 100% 协议兼容，既有 SDK 与客户端的代码不动 |
| **稳定分组可用率 99%+** | 多供应商轮换兜底；只有上游真出错（断线、报错、总超时）才切换，首字慢不换、不丢长上下文 |
| **模型绝不降级** | 请求直达已验证上游，绝不静默替换模型 |
| **隐私保护** | API 密钥、私钥块、邮箱、手机号、银行卡、身分证号与 IP 在送往上游前换成占位符，回复时在网关还原 |
| **计费透明** | 缓存命中只收缓存价；单价、分组倍率、实际扣费逐条写入用量日志，可导出 CSV |
| **低价与稳定双信道** | 福利分组低至官方价 **0.01 倍率起**；低价渠道走批量信道、稳定渠道挂多家厂商，主流模型常见为官方价 2–5 折，即时价格见[模型广场](https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect) |
| **随充随用** | 美元计费、无最低消费、无月费、余额不过期；支付宝 / 微信 / 加密货币 / Pay by Card |
| **全球线路优化** | Cloudflare 全球节点与香港节点，国内直连、台湾香港海外皆快 |

## 为什么要用 Connect

不装客户端也能用，改两个环境变量或一个设置档就行。Connect 把这一步变成一颗按钮：登录后选好分组与模型，按「**一键配置**」，设置档自动写入；既有设置会先备份再合并，不会覆盖你其他的供应商。

| 客户端 | 写入位置 | 协议 |
|---|---|---|
| Codex | `~/.codex/config.toml` + `auth.json` | OpenAI Responses |
| Claude Code | `~/.claude/settings.json` | Anthropic Messages |
| Gemini CLI | `~/.gemini/.env` + `settings.json` | Gemini 原生 `v1beta` |
| OpenCode | `~/.config/opencode/opencode.jsonc` | OpenAI 兼容 |

## 快速开始

1. **注册**：到 [olithm.com](https://olithm.com/login?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect) 注册帐号。
2. **储值**：进入[钱包](https://olithm.com/wallet?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect)储值（美元计费、无最低消费、余额不过期；支持支付宝 / 微信 / 加密货币 / Pay by Card）。
3. **下载 Connect**：到 [Releases](https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest) 下载 `Olithm.exe`（单档、免安装、免 Python）。
4. **一键配置**：输入卡号或登录，选择分组与模型，按「**一键配置**」。
5. 打开 Codex / Claude Code / Gemini CLI / OpenCode 直接开始使用；按量计费，每一笔都能在[控制台](https://olithm.com/dashboard/overview?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect)查明。

## 不装客户端，手动接入

把 Base URL 指向 OlithmRouter、填入你的 API Key，其余保持不变：

| 协议 | Base URL | 适用 |
|---|---|---|
| OpenAI | `https://hk.olithm.com/v1` | Codex、OpenClaw、各类 OpenAI SDK 与兼容客户端 |
| Anthropic | `https://hk.olithm.com`（`/v1/messages`） | Claude Code 等原生 Anthropic 客户端 |
| Gemini | `https://hk.olithm.com/v1beta` | Gemini CLI、Google GenAI SDK |

```bash
<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/dirty1234dirty-dev/OLAPIConnect?style=flat-square"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://www.olithm.com/me"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

# OpenAI 兼容（macOS / Linux；Windows PowerShell 改用 $env:NAME="value"）
export OPENAI_BASE_URL="https://hk.olithm.com/v1"
export OPENAI_API_KEY="sk-..."

# Claude Code
export ANTHROPIC_BASE_URL="https://hk.olithm.com"
export ANTHROPIC_AUTH_TOKEN="sk-..."

# Gemini CLI（Gemini 原生 /v1beta）
export GOOGLE_GEMINI_BASE_URL="https://hk.olithm.com/v1beta"
export GEMINI_API_KEY="sk-..."
```

OpenCode（`~/.config/opencode/opencode.json`）：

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

更多语言范例与 OpenClaw、CC-Switch 接入教学见 [API 文档](https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect)。

## 分组与计费

| 分组 | 适合 | 说明 |
|---|---|---|
| **低价渠道** | 日常编程、大量调用 | 走批量信道所以便宜；低价分组的 24 小时可用率长期在 99% 以上 |
| **稳定渠道** | 高精度编程、生产环境 | 背后挂多家第三方与大型厂商信道，官方接口出问题时自动切换 |
| **福利分组** | 试用、非敏感任务 | **低至官方价 0.01 倍率起**，但不保证可用率；**内容会提供给合作方用于模型训练，请勿提交敏感信息** |
| **企业方案** | 周用量超过 1 Billion tokens 的团队 | 专属报价、接入评估与容量规划、1 对 1 技术支持；[联系我们](https://www.olithm.com/support) |

费用 =（输入 tokens × 输入单价 + 输出 tokens × 输出单价 + 缓存 tokens × 缓存单价）÷ 1,000,000 × 分组倍率。福利分组低至官方价 **0.01 倍率起**；主流模型的低价 / 稳定渠道常见为官方价 2–5 折，即时价格以[模型广场](https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect)为准。

## 常见问题

- **额度会过期吗？** 不会。想充就充、随时使用，没有订阅或月费。
- **我的数据会被拿去训练模型吗？** 低价渠道与稳定渠道不会：Prompt 与结果只用于路由、计量、计费、防滥用与技术支持，不用于训练，也不出售。福利分组除外，请勿在其中提交敏感信息。
- **首字很久会换上游吗？** 不会。只有上游真的返回错误（断线、报错、总超时）才自动切换到下一家供应商。
- **充值后可以退款吗？** 不支持退款，请按实际用量储值；对帐目有疑问可联系客服核对。
- **Key 安全吗？** 密钥只存在于你的电脑与 OlithmRouter 服务器，不经第三方。请存放在环境变量或密钥管理服务，勿写入前端或提交到 Git。

## 下载

到 [Releases](https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest) 下载 `Olithm.exe`：单档、免安装、免 Python，客户端本身免费。

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest/download/Olithm.exe"><img src="https://img.shields.io/badge/%E4%B8%8B%E8%BC%89-Olithm.exe-2EA043?style=for-the-badge&logo=windows&logoColor=white" alt="下载 Olithm.exe"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect"><img src="https://img.shields.io/badge/%E5%AE%98%E7%B6%B2-olithm.com-4F9DFF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="官网"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect"><img src="https://img.shields.io/badge/%E6%A8%A1%E5%9E%8B%E5%BB%A3%E5%A0%B4-%E5%8D%B3%E6%99%82%E5%83%B9%E6%A0%BC-2EA043?style=for-the-badge" alt="模型广场"></a>
</p>

## 联系

- 官网：[olithm.com](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect)
- 客服（72 小时内回复）：[www.olithm.com/support](https://www.olithm.com/support)
- 邀请返现：[www.olithm.com/invite](https://www.olithm.com/invite)
- QQ 3021143916 · 微信 wxid_008nf87dt6qt22 · Discord rtu70#7073 · LINE zhangkai97

---

<div align="center">
  <sub>OlithmRouter Connect 由 <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect">OLITHM</a> 制作。如果这个工具帮上了忙，欢迎给个 Star。</sub>
</div>

---

<!-- community:start -->
## 贡献者与社群

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/OLAPIConnect&max=100&columns=14" alt="OlithmRouter Connect 贡献者" />
  </a>
</p>

[完整贡献名单](https://github.com/dirty1234dirty-dev/OLAPIConnect/graphs/contributors) · [系列贡献墙](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

这个仓库是产品文档与下载镜像，原代码与二进位文件依产品授权提供。

- [参与贡献](CONTRIBUTING.md)：问题回报、文档修正、范例补充、PR
- [行为准则](CODE_OF_CONDUCT.md)：让讨论保持专业与友善
- [安全性政策](SECURITY.md)：漏洞请私下回报，不要开公开 Issue
- [支持与赞助](SUPPORT.md)：取得协助、企业合作、赞助这个项目
- [Discussions](https://github.com/dirty1234dirty-dev/OLAPIConnect/discussions)：提问、分享用法、投票选下一批功能

如果这个项目帮你省下时间，欢迎按 Star、分享给需要的人，或通过 [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) 或 [olithm.com/me](https://www.olithm.com/me)（充值额度可同时用于 OlithmRouter 中转，也视为赞助） 支持后续维护。
<!-- community:end -->

<details>
<summary>🔎 关键词 / Keywords：LLM API 中转站客户端 · 一键配置 Codex / Claude Code / Gemini CLI（点开展开）</summary>

**繁中**：API 中转站客户端、一键配置、Codex 配置工具、Claude Code 配置工具、Gemini CLI 配置工具、OpenCode 配置、便宜 API、API 网关客户端、免翻墙、国内直连、两岸线路优化

**English**: llm api gateway client · one-click setup · codex config tool · claude code config · gemini cli config · opencode config · cheap llm api · openai compatible · claude code proxy · codex proxy · no-vpn china access

</details>
