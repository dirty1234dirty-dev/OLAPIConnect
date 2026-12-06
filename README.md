<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-hero-dark.png">
      <img src="assets/router-hero-light.png" alt="OlithmRouter — 統一 LLM API 中轉站" width="100%">
    </picture>
  </a>

  <h1>OlithmRouter Connect</h1>

  <p>
    <b>一鍵把 OlithmRouter 接入 Codex · Claude Code · Gemini CLI · OpenCode</b><br>
    Windows 桌面客戶端，免手動改設定檔、免複製金鑰、免翻牆設定。
  </p>

  <p>
    <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect"><img alt="官網" src="https://img.shields.io/badge/%E5%AE%98%E7%B6%B2-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
    <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest"><img alt="最新版本" src="https://img.shields.io/github/v/release/dirty1234dirty-dev/OLAPIConnect?style=flat-square&labelColor=0D1117"></a>
    <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest"><img alt="下載次數" src="https://img.shields.io/github/downloads/dirty1234dirty-dev/OLAPIConnect/total?style=flat-square&labelColor=0D1117"></a>
    <img alt="平台" src="https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Windows-0078D4?style=flat-square&logo=windows&logoColor=white">
    <img alt="費用" src="https://img.shields.io/badge/%E5%AE%A2%E6%88%B6%E7%AB%AF-%E5%85%8D%E8%B2%BB-2EA043?style=flat-square">
  </p>

  <p><a href="README.en.md">English</a> · <b>繁體中文</b> · <a href="README.zh-CN.md">简体中文</a></p>
</div>

## OlithmRouter 是什麼

**[OlithmRouter](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect)** 是 OLITHM 自營的**統一 LLM API 中轉站**：**一個 API Key、一個 Base URL**，同一個域名原生支援三種協議，接入 GPT、Claude、Gemini、Grok、DeepSeek、GLM、Kimi、MiniMax 等模型，以及生圖與語音模型。福利分組**低至官方價 0.01 倍率起**；低價與穩定渠道的主流模型常見為官方價 2–5 折。 

| 特點 | 說明 |
| --- | --- |
| **三協議，一個入口** | OpenAI `/v1`、Anthropic `/v1/messages`、Gemini `/v1beta` 在同一個域名上，網關自動互轉 |
| **只改一行 Base URL** | 100% 協議相容，既有 SDK 與客戶端的程式碼不動 |
| **穩定分組可用率 99%+** | 多供應商輪換兜底；只有上游真出錯（斷線、報錯、總超時）才切換，首字慢不換、不丟長上下文 |
| **模型絕不降級** | 請求直達已驗證上游，絕不靜默替換模型 |
| **隱私保護** | API 金鑰、私鑰塊、郵箱、手機號、銀行卡、身分證號與 IP 在送往上游前換成佔位符，回覆時在網關還原 |
| **計費透明** | 快取命中只收快取價；單價、分組倍率、實際扣費逐條寫入用量日誌，可匯出 CSV |
| **低價與穩定雙通道** | 福利分組低至官方價 **0.01 倍率起**；低價渠道走批量通道、穩定渠道掛多家廠商，主流模型常見為官方價 2–5 折，即時價格見[模型廣場](https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect) |
| **隨充隨用** | 美元計費、無最低消費、無月費、餘額不過期；支付寶 / 微信 / 加密貨幣 / Pay by Card |
| **全球線路優化** | Cloudflare 全球節點與香港節點，國內直連、台灣香港海外皆快 |

## 為什麼要用 Connect

不裝客戶端也能用，改兩個環境變數或一個設定檔就行。Connect 把這一步變成一顆按鈕：登入後選好分組與模型，按「**一鍵配置**」，設定檔自動寫入；既有設定會先備份再合併，不會覆蓋你其他的供應商。

| 客戶端 | 寫入位置 | 協議 |
|---|---|---|
| Codex | `~/.codex/config.toml` + `auth.json` | OpenAI Responses |
| Claude Code | `~/.claude/settings.json` | Anthropic Messages |
| Gemini CLI | `~/.gemini/.env` + `settings.json` | Gemini 原生 `v1beta` |
| OpenCode | `~/.config/opencode/opencode.jsonc` | OpenAI 相容 |

## 快速開始

1. **註冊**：到 [olithm.com](https://olithm.com/login?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect) 註冊帳號。
2. **儲值**：進入[錢包](https://olithm.com/wallet?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect)儲值（美元計費、無最低消費、餘額不過期；支援支付寶 / 微信 / 加密貨幣 / Pay by Card）。
3. **下載 Connect**：到 [Releases](https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest) 下載 `Olithm.exe`（單檔、免安裝、免 Python）。
4. **一鍵配置**：輸入卡號或登入，選擇分組與模型，按「**一鍵配置**」。
5. 打開 Codex / Claude Code / Gemini CLI / OpenCode 直接開始使用；按量計費，每一筆都能在[控制台](https://olithm.com/dashboard/overview?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect)查明。

## 不裝客戶端，手動接入

把 Base URL 指向 OlithmRouter、填入你的 API Key，其餘保持不變：

| 協議 | Base URL | 適用 |
|---|---|---|
| OpenAI | `https://hk.olithm.com/v1` | Codex、OpenClaw、各類 OpenAI SDK 與相容客戶端 |
| Anthropic | `https://hk.olithm.com`（`/v1/messages`） | Claude Code 等原生 Anthropic 客戶端 |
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

# OpenAI 相容（macOS / Linux；Windows PowerShell 改用 $env:NAME="value"）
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

更多語言範例與 OpenClaw、CC-Switch 接入教學見 [API 文檔](https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect)。

## 分組與計費

| 分組 | 適合 | 說明 |
|---|---|---|
| **低價渠道** | 日常編程、大量呼叫 | 走批量通道所以便宜；低價分組的 24 小時可用率長期在 99% 以上 |
| **穩定渠道** | 高精度編程、生產環境 | 背後掛多家第三方與大型廠商通道，官方接口出問題時自動切換 |
| **福利分組** | 試用、非敏感任務 | **低至官方價 0.01 倍率起**，但不保證可用率；**內容會提供給合作方用於模型訓練，請勿提交敏感資訊** |
| **企業方案** | 週用量超過 1 Billion tokens 的團隊 | 專屬報價、接入評估與容量規劃、1 對 1 技術支持；[聯繫我們](https://www.olithm.com/support) |

費用 =（輸入 tokens × 輸入單價 + 輸出 tokens × 輸出單價 + 快取 tokens × 快取單價）÷ 1,000,000 × 分組倍率。福利分組低至官方價 **0.01 倍率起**；主流模型的低價 / 穩定渠道常見為官方價 2–5 折，即時價格以[模型廣場](https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect)為準。

## 常見問題

- **額度會過期嗎？** 不會。想充就充、隨時使用，沒有訂閱或月費。
- **我的資料會被拿去訓練模型嗎？** 低價渠道與穩定渠道不會：Prompt 與結果只用於路由、計量、計費、防濫用與技術支持，不用於訓練，也不出售。福利分組除外，請勿在其中提交敏感資訊。
- **首字很久會換上游嗎？** 不會。只有上游真的返回錯誤（斷線、報錯、總超時）才自動切換到下一家供應商。
- **充值後可以退款嗎？** 不支援退款，請按實際用量儲值；對帳目有疑問可聯繫客服核對。
- **Key 安全嗎？** 金鑰只存在於你的電腦與 OlithmRouter 伺服器，不經第三方。請存放在環境變數或密鑰管理服務，勿寫入前端或提交到 Git。

## 下載

到 [Releases](https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest) 下載 `Olithm.exe`：單檔、免安裝、免 Python，客戶端本身免費。

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest/download/Olithm.exe"><img src="https://img.shields.io/badge/%E4%B8%8B%E8%BC%89-Olithm.exe-2EA043?style=for-the-badge&logo=windows&logoColor=white" alt="下載 Olithm.exe"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect"><img src="https://img.shields.io/badge/%E5%AE%98%E7%B6%B2-olithm.com-4F9DFF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="官網"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect"><img src="https://img.shields.io/badge/%E6%A8%A1%E5%9E%8B%E5%BB%A3%E5%A0%B4-%E5%8D%B3%E6%99%82%E5%83%B9%E6%A0%BC-2EA043?style=for-the-badge" alt="模型廣場"></a>
</p>

## 聯絡

- 官網：[olithm.com](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect)
- 客服（72 小時內回覆）：[www.olithm.com/support](https://www.olithm.com/support)
- 邀請返現：[www.olithm.com/invite](https://www.olithm.com/invite)
- QQ 3021143916 · 微信 wxid_008nf87dt6qt22 · Discord rtu70#7073 · LINE zhangkai97

---

<div align="center">
  <sub>OlithmRouter Connect 由 <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect">OLITHM</a> 製作。如果這個工具幫上了忙，歡迎給個 Star。</sub>
</div>

---

<!-- community:start -->
## 貢獻者與社群

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/OLAPIConnect&max=100&columns=14" alt="OlithmRouter Connect 貢獻者" />
  </a>
</p>

[完整貢獻名單](https://github.com/dirty1234dirty-dev/OLAPIConnect/graphs/contributors) · [系列貢獻牆](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

這個倉庫是產品文件與下載鏡像，原始碼與二進位檔案依產品授權提供。

- [參與貢獻](CONTRIBUTING.md)：問題回報、文件修正、範例補充、PR
- [行為準則](CODE_OF_CONDUCT.md)：讓討論保持專業與友善
- [安全性政策](SECURITY.md)：漏洞請私下回報，不要開公開 Issue
- [支援與贊助](SUPPORT.md)：取得協助、企業合作、贊助這個專案
- [Discussions](https://github.com/dirty1234dirty-dev/OLAPIConnect/discussions)：提問、分享用法、投票選下一批功能

如果這個專案幫你省下時間，歡迎按 Star、分享給需要的人，或透過 [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) 或 [olithm.com/me](https://www.olithm.com/me)（充值額度可同時用於 OlithmRouter 中轉，也視為贊助） 支持後續維護。
<!-- community:end -->

<details>
<summary>🔎 關鍵詞 / Keywords：LLM API 中轉站客戶端 · 一鍵配置 Codex / Claude Code / Gemini CLI（點開展開）</summary>

**繁中**：API 中轉站客戶端、一鍵配置、Codex 配置工具、Claude Code 配置工具、Gemini CLI 配置工具、OpenCode 配置、便宜 API、API 網關客戶端、免翻牆、國內直連、兩岸線路優化

**English**: llm api gateway client · one-click setup · codex config tool · claude code config · gemini cli config · opencode config · cheap llm api · openai compatible · claude code proxy · codex proxy · no-vpn china access

</details>
