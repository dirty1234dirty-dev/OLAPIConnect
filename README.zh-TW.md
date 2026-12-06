<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-hero-dark.png">
      <img src="assets/router-hero-light.png" alt="OlithmRouter — 統一 LLM API 中轉站" width="100%">
    </picture>
  </a>

  <h1>OlithmRouter Connect</h1>

  <h3>一鍵把 OlithmRouter 中轉接入 Codex、Claude Code、Claude Desktop、Gemini CLI、OpenCode、CodeBuddy 與 Kimi Code</h3>

  <p>免費的 Windows 桌面客戶端。登入、選分組與模型、按「一鍵配置」——設定檔由 Connect 寫好，原檔先備份，選擇會記住。內建對話視窗，不必碰任何設定檔就能先測試中轉。</p>

  <p>
    <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect"><img alt="官網" src="https://img.shields.io/badge/website-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
    <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest"><img alt="最新版本" src="https://img.shields.io/github/v/release/dirty1234dirty-dev/OLAPIConnect?style=flat-square&labelColor=0D1117"></a>
    <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest"><img alt="下載次數" src="https://img.shields.io/github/downloads/dirty1234dirty-dev/OLAPIConnect/total?style=flat-square&labelColor=0D1117"></a>
    <img alt="平台" src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4?style=flat-square&logo=windows&logoColor=white">
    <img alt="檔案大小" src="https://img.shields.io/badge/download-17.5%20MB-2EA043?style=flat-square">
    <img alt="客戶端價格" src="https://img.shields.io/badge/client-free-2EA043?style=flat-square">
  </p>

  <p><a href="README.md">English</a> · <b>繁體中文</b> · <a href="README.zh-CN.md">简体中文</a></p>

  <p><a href="#download">下載</a> · <a href="#quick-start">快速開始</a> · <a href="#features">功能</a> · <a href="#groups-and-billing">價格</a> · <a href="#faq">常見問題</a> · <a href="https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect">文件</a></p>
</div>

## 為什麼用 Connect？

Codex、Claude Code、Gemini CLI 與 OpenCode 各讀一種設定格式：TOML、JSON、JSONC 與 `.env`。要把其中一個接到新的 API 中轉站，得先找到正確的檔案、看懂它的結構、記得備份，還不能弄壞原本已有的供應商。四個都做一遍，一個下午就過去了。

Connect 把這件事變成一顆按鈕。它登入你的 OlithmRouter 帳號，為你選的分組建立或重用金鑰，然後只把「連線相關」的欄位合併進各工具自己的設定檔——你原有的其他供應商、hooks、MCP 伺服器與註解都保持原樣。

- **一個程式、七個客戶端** — Codex、Claude Code、Claude Desktop、Gemini CLI、OpenCode、CodeBuddy 與 Kimi Code。Connect 會偵測你裝了哪些，只配置你選的那一個。
- **一鍵配置** — 登入、選分組與模型、按下按鈕。不用複製金鑰、不用手改設定、不用自己寫環境變數。
- **原有設定不會消失** — 每個檔案在改動前都先備份，且只替換 Connect 負責的欄位。
- **只列出真的能呼叫的模型** — 模型選單由即時目錄與你的分組產生，不是寫死的清單，且每次啟動都會重新抓取。
- **內建對話** — 在同一個視窗裡先測模型、分組與餘額，再決定要不要寫入設定。
- **客戶端免費，API 用多少付多少** — 程式本身不收費，只有經過中轉站的用量要付錢。

## 介面

視窗分成三個部分，設定頁就是首頁。

| 頁面 | 內容 |
| --- | --- |
| **接入**（首頁） | 錢包餘額；Codex、Claude Code、Claude Desktop、Gemini CLI、OpenCode、CodeBuddy、Kimi Code 各一張卡片，顯示配置狀態、分組選單、模型選單、**一鍵配置**，以及終端機／桌面版啟動按鈕 |
| **對話** | 對中轉站的串流對話、本機對話紀錄、停止按鈕與三個起始提示 |
| **帳號** | 使用者名稱、餘額與手動重新整理、充值、管理 API 金鑰、登出 |

## 下載與安裝

<a id="download"></a>

### 系統需求

- **Windows 10 或 Windows 11，64 位元**
- **Microsoft Edge WebView2 執行階段** — Windows 11 與更新過的 Windows 10 已內建；若缺少，可從微軟官網免費安裝
- 約 **17 MB** 磁碟空間；免系統管理員權限、免 Python、免 Node.js
- AI 工具本身要另外安裝。Connect 負責「配置」Codex、Claude Code、Gemini CLI 或 OpenCode，不會替你安裝它們

### Windows

從 [Releases](https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest) 下載 `Olithm.exe`。它是單一免安裝執行檔：沒有安裝程式、沒有常駐服務。放在哪裡都行，直接執行。

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest/download/Olithm.exe"><img src="https://img.shields.io/badge/download-Olithm.exe%20v1.2.4-2EA043?style=for-the-badge&logo=windows&logoColor=white" alt="下載 Olithm.exe"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect"><img src="https://img.shields.io/badge/website-olithm.com-4F9DFF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="官網"></a>
</p>

### 驗證下載

目前版本：**v1.2.4**，18,364,928 位元組。執行前先比對雜湊：

```powershell
Get-FileHash .\Olithm.exe -Algorithm SHA256
# 預期值：d8dd98ec4eed1fe93f5844beab32aaa640f5a44c0ce702ffea774bc372c3d40e
```

### 第一次啟動

執行檔沒有程式碼簽章，Windows SmartScreen 可能顯示「Windows 已保護您的電腦」。請選 **更多資訊 → 仍要執行**。接著用你的 olithm.com 帳號密碼登入即可——不需要自己建立或貼上 API 金鑰。

## 快速開始

1. **註冊帳號** — [olithm.com/login](https://olithm.com/login?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect)。
2. **充值錢包** — [olithm.com/wallet](https://olithm.com/wallet?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect)。以美元計價，最低 $5，無訂閱、無有效期。
3. **下載 `Olithm.exe`** — 從 [Releases](https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest) 取得。
4. **登入 Connect** — 首頁會顯示你的餘額。
5. **配置客戶端** — 在 Codex、Claude Code、Gemini CLI 或 OpenCode 的卡片上選好分組與模型，按 **一鍵配置**。卡片會列出寫入的檔案與保留的備份。
6. **開啟工具** — 按卡片上的 **終端機** 或桌面版按鈕，或重新開啟終端機後照常執行該客戶端。
7. **（可選）先測試** — 開 **對話**，選模型送出一則訊息；若回答能串流回來，代表中轉與金鑰都正常。

## 功能

<a id="features"></a>

### Connect 會寫入什麼

| 客戶端 | 檔案 | 協議 | 改了什麼 |
| --- | --- | --- | --- |
| **Codex**（CLI＋桌面版） | `~/.codex/config.toml`、`~/.codex/auth.json` | OpenAI Responses | 供應商區塊：中轉 Base URL、模型與金鑰 |
| **Claude Code**（CLI＋Claude 桌面版） | `~/.claude/settings.json`；若存在則一併寫 `%APPDATA%\Claude\claude_desktop_config.json` | Anthropic Messages | `env` 區塊：Base URL、驗證權杖、各模型欄位 |
| **Gemini CLI** | `~/.gemini/.env`、`~/.gemini/settings.json` | Gemini 原生 `v1beta` | Base URL 與 API 金鑰 |
| **OpenCode**（CLI＋桌面版） | `~/.config/opencode/opencode.jsonc`（或 `.json`） | OpenAI 相容 | `provider` 區塊：Base URL、金鑰與模型 |
| **Claude Desktop** | `%LOCALAPPDATA%\Claude-3p\configLibrary` 閘道設定；兩個 Claude 設定檔的 `deploymentMode` | Anthropic Messages | 3p 部署：閘道網址、金鑰與模型清單 |
| **CodeBuddy** | `~/.codebuddy/models.json`、`~/.codebuddy/settings.json` | OpenAI 相容 | 自訂模型項目＋預設模型 |
| **Kimi Code** | `~/.kimi-code/config.toml` | OpenAI 相容 | `providers.olithm`、`models` 與 `default_model` |

Codex、Claude Code、Gemini CLI 與 OpenCode 會指向**香港直連節點**（`http://103.219.192.34`）——中國內地延遲最低的入口；Claude Desktop、CodeBuddy 與 Kimi Code 走 TLS 端點 `https://hk.olithm.com`。兩者是同一套中轉，詳見[不用客戶端直接接 API](#manual-setup)。

### 一鍵配置，但不破壞原有設定

- **先備份，再合併。** 每個檔案改寫前都複製成 `<檔名>.olapi-bak-<時間戳>`，且只替換 Connect 負責的欄位。其他供應商、MCP 伺服器、hooks 與註解都會保留。
- **壞檔不會被寫成半個檔。** 既有 JSON 若解析不了，Connect 會從空物件重新開始（備份已在磁碟上），而不是硬猜。
- **一個分組一把金鑰，自動建立。** 登入後，Connect 會為你選的分組建立或重用名為 `OLAPI 一键接入` 的金鑰，金鑰不會跨分組混用。
- **Claude Code 正確對映。** Claude 的每個模型欄位（Opus、Sonnet、Haiku、Fable 與小模型欄位）都會指向中轉站實際提供的模型；標題與摘要走便宜模型，長對話不會用旗艦價計費。
- **Claude Desktop 是獨立開關。** 桌面版不讀 Claude Code 的設定檔：Connect 會把閘道設定寫進 Claude-3p 的 config library，並把 `deploymentMode` 設成 `3p`，這才是桌面版接受第三方閘道的方式。
- **金鑰不經過命令列。** 寫設定的程式透過環境變數取得金鑰，不會出現在參數列，也不會被寫進安裝目錄的任何檔案。

### 分組與模型

- 分組選單只顯示你的帳號能用的分組；模型選單只顯示該分組能呼叫的模型。
- 目錄在每次啟動時抓取，中轉站新增或下架模型，客戶端不用更新就看得到。
- 分組與模型的選擇會按客戶端分別記住，每個工具可以用不同的價格／穩定度組合。

### 內建對話

- 對同一套中轉站串流回覆，可隨時停止。
- 對話存在你的電腦（最近 60 則）並列在側欄，不會上傳。
- 三個起始提示——寫段程式、潤飾文字、解釋 API 中轉——也可以自由提問。
- 在寫入任何設定檔之前，先確認餘額、分組權限與模型可用性。

### 帳號、金鑰與餘額

- 首頁與帳號頁都會顯示餘額；充值到帳有延遲時，可按重新整理重抓。
- **充值**與**管理 API 金鑰**會在瀏覽器開啟控制台。
- 登出會清除工作階段；密碼不會寫入磁碟。

### 狀態偵測與啟動

- 每張卡片依磁碟上的設定檔顯示該客戶端是否已配置。
- Connect 會在 `PATH` 找 CLI，也會找桌面版（Codex、Claude 是 Microsoft Store 套件，OpenCode 是安裝路徑）；只有真的裝了才顯示啟動按鈕，不給死按鈕。
- 啟動會開一個終端機執行該客戶端，或直接開啟桌面版。

### 隱私與錯誤訊息

- 憑證只在你的電腦與 olithm.com／香港節點之間流動，Connect 不會傳給任何第三方。
- 中轉站的錯誤會改寫成白話訊息（「餘額不足，請先充值」、「此金鑰的分組不允許該模型」）。上游供應商名稱、內部頻道名與供應商連結不會出現在對話視窗。
- 請求紀錄、花費與逐筆明細都在你的[控制台](https://olithm.com/dashboard/overview?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect)。

## 分組與計費

<a id="groups-and-billing"></a>

| 分組 | 適合 | 說明 |
| --- | --- | --- |
| **低價渠道** | 日常寫程式、高頻呼叫 | 走批量渠道；該分組 24 小時可用率一直維持在 99% 以上 |
| **穩定渠道** | 精準寫程式、正式環境 | 同一入口後面有多家部署與大廠；上游出問題會自動切換 |
| **福利分組** | 試用、非敏感任務 | **低至官方價 0.01 倍率起**，不保證可用率。**內容會提供給合作方訓練模型——切勿提交敏感資訊** |
| **企業方案** | 每週超過 10 億 token 的團隊 | 專屬價格、上線評估、容量規劃與一對一支援；[聯絡我們](https://www.olithm.com/support) |

費用 =（輸入 token × 輸入價 + 輸出 token × 輸出價 + 快取 token × 快取價）÷ 1,000,000 × 分組倍率。

福利分組**低至官方價 0.01 倍率起**；低價與穩定渠道的主流模型常見為官方價 **2–5 折**。[模型廣場](https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect)可看各分組即時價格。

## 不用客戶端，直接接 API

<a id="manual-setup"></a>

Connect 只是方便，不是必需。任何 OpenAI、Anthropic 或 Gemini 相容的客戶端都能直接使用中轉站；macOS 與 Linux 使用者走這條路。

| 協議 | Base URL | 用於 |
| --- | --- | --- |
| OpenAI | `https://hk.olithm.com/v1` | Codex、OpenClaw、OpenAI SDK 與相容客戶端 |
| Anthropic | `https://hk.olithm.com`（`/v1/messages`） | Claude Code 與原生 Anthropic 客戶端 |
| Gemini | `https://hk.olithm.com/v1beta` | Gemini CLI、Google GenAI SDK |

```bash
# OpenAI 相容（Windows PowerShell：$env:NAME="value"）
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

OpenClaw 與 cc-switch 的接入說明在 [API 文件](https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect)。

## 常見問題

<a id="faq"></a>

<details>
<summary><strong>Connect 支援哪些工具？</strong></summary>

Codex（CLI 與桌面版）、Claude Code、Claude Desktop、Gemini CLI、OpenCode（CLI 與桌面版）、CodeBuddy 與 Kimi Code。每個工具在設定頁都有自己的卡片，Connect 只會為它真的在你電腦上找到的工具顯示啟動按鈕。
</details>

<details>
<summary><strong>需要 Python、Node.js 或編譯器嗎？</strong></summary>

不需要。`Olithm.exe` 是單一免安裝執行檔，所有元件都打包在裡面；唯一用到的執行階段是 Windows 11 與更新版 Windows 10 內建的 WebView2。
</details>

<details>
<summary><strong>Connect 會幫我安裝 Codex 或 Claude Code 嗎？</strong></summary>

不會。請先裝好 AI 工具，再用 Connect 把它指向 OlithmRouter。Connect 配置既有的安裝，不會下載或更新工具本身。
</details>

<details>
<summary><strong>會覆蓋我原有的供應商與設定嗎？</strong></summary>

不會。Connect 會把每個檔案備份成 `<檔名>.olapi-bak-<時間戳>`，只合併它負責的欄位。其他供應商、MCP 伺服器、hooks 與註解都會留著。想回到原狀，把備份檔還原即可。
</details>

<details>
<summary><strong>備份檔在哪裡？</strong></summary>

就在被改動的檔案旁邊，例如 `~/.claude/settings.json.olapi-bak-20261206-211500`。設定卡片會列出上一次執行寫入的檔案與備份。
</details>

<details>
<summary><strong>客戶端要錢嗎？</strong></summary>

不用。Connect 免費，只有你帳號上的 API 用量要付費，以美元計價、無訂閱。
</details>

<details>
<summary><strong>為什麼 Windows 會跳出警告？</strong></summary>

執行檔沒有程式碼簽章，SmartScreen 會把所有新的未簽章程式當成未知。請先比對上面的 SHA-256，再選 **更多資訊 → 仍要執行**。寫設定的程式（`apply_config.ps1`）內容可直接閱讀，也不會要求系統管理員權限。
</details>

<details>
<summary><strong>macOS 或 Linux 能用嗎？</strong></summary>

目前不行，客戶端只支援 Windows。macOS 或 Linux 請直接接 API，見[不用客戶端直接接 API](#manual-setup)。
</details>

<details>
<summary><strong>我的資料會被用來訓練嗎？</strong></summary>

低價與穩定渠道不會：提示與結果只用於路由、計量、計費、防濫用與客服，不用於訓練、也不出售。福利分組是例外——內容會提供給合作方訓練模型，請勿在該分組提交敏感資訊。
</details>

<details>
<summary><strong>餘額用完會怎樣？</strong></summary>

請求會在上游之前被擋下，不會把餘額扣成負數。到控制台充值即可；充值到帳可能有一點延遲，客戶端的餘額旁有重新整理按鈕。
</details>

<!-- community:start -->
## 貢獻者與社群

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/OLAPIConnect&max=100&columns=14" alt="OlithmRouter Connect 貢獻者" />
  </a>
</p>

[完整貢獻者名單](https://github.com/dirty1234dirty-dev/OLAPIConnect/graphs/contributors) · [系列貢獻者牆](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

本倉庫是文件與下載鏡像；原始碼與執行檔依產品授權條款提供。

- [參與貢獻](CONTRIBUTING.md)：問題回報、文件修正、範例與 pull request
- [行為準則](CODE_OF_CONDUCT.md)：保持討論專業、友善
- [安全政策](SECURITY.md)：漏洞請私下回報，不要開公開 issue
- [支援與贊助](SUPPORT.md)：取得協助、洽談合作、贊助專案
- [討論區](https://github.com/dirty1234dirty-dev/OLAPIConnect/discussions)：提問、分享用法、對路線圖投票

如果這個專案替你省下時間，歡迎給顆星、分享給需要的人，或透過 [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) 或 [olithm.com/me](https://www.olithm.com/me) 支持維護（充值額度可直接在中轉站使用，視同贊助）。
<!-- community:end -->

## Star 成長

<p align="center">
  <a href="https://star-history.com/#dirty1234dirty-dev/OLAPIConnect&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=dirty1234dirty-dev/OLAPIConnect&type=Date&theme=dark">
      <img src="https://api.star-history.com/svg?repos=dirty1234dirty-dev/OLAPIConnect&type=Date" alt="OLAPIConnect 的 Star 成長" width="600">
    </picture>
  </a>
</p>

---

<div align="center">
  <sub>OlithmRouter Connect 由 <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=OLAPIConnect">OLITHM</a> 打造。如果它替你省下時間，歡迎給顆星。</sub>
</div>

<details>
<summary>🔎 關鍵詞 / Keywords：LLM API 中轉站客戶端 · 一鍵配置 Codex / Claude Code / Gemini CLI（點開展開）</summary>

**繁中**：API 中轉站客戶端、一鍵配置、Codex 配置工具、Claude Code 設定、Gemini CLI 設定、OpenCode 設定、便宜 API、API 網關、免翻牆、國內直連、Windows 桌面客戶端

**English**: llm api gateway client · one-click setup · codex config tool · claude code setup · gemini cli config · opencode config · cheap llm api · openai compatible · anthropic compatible · gemini compatible · windows desktop client · no-vpn china access

</details>