# Kimi CLI Usage Monitor

Track Moonshot API quotas and usage in the terminal. Run a single check or leave the Rich dashboard open for periodic updates.

用終端機查詢 Moonshot API 的額度與使用量，可單次查詢或定時更新儀表板。

| Provider / 服務 | Status / 支援範圍 |
|---|---|
| Moonshot CN · `api.moonshot.cn` | Queries `/users/me` for quota fields · 查詢帳號額度欄位 |
| Moonshot Global · `api.moonshot.ai` | Same parser, international endpoint · 使用國際端點 |
| Kimi Code · `api.kimi.com` | OAuth detection only · 可偵測認證，尚未實作訂閱用量查詢 |

[Install / 安裝](#-installation--安裝) · [Quick start / 快速開始](#-quick-start--快速開始) · [Provider options / 端點](#provider-options--提供商選項) · [FAQ / 常見問題](#-faq--常見問題)

<p align="center">
  <a href="https://github.com/tboydar/kimi-usage-monitor">
    <img src="https://img.shields.io/badge/python-3.9+-blue.svg" alt="Python 3.9+">
  </a>
  <a href="https://github.com/tboydar/kimi-usage-monitor/blob/main/LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT">
  </a>
  <a href="https://github.com/psf/black">
    <img src="https://img.shields.io/badge/code%20style-black-000000.svg" alt="Code style: black">
  </a>
</p>

---

## Example output / 示意畫面

Sample data only. Available fields depend on the API response.

以下為示例資料。可顯示的欄位取決於服務回應。

```
🌙 Kimi Usage Monitor
══════════════════════════════════════════════════
Last updated: 2024-03-16 15:30:00
══════════════════════════════════════════════════

Token Usage
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  24.0%
                                            3.8M remaining

📊 Usage Statistics
Metric          Value         Percentage
─────────────────────────────────────────
Total Quota     5.0M          100%
Used            1.2M          24.0%
Remaining       3.8M          76.0%
Today's Usage   125K
This Week       890K
Total Cost      $0.50

📋 Plan Information
┌─────────────────────────────────────┐
│ Plan: PRO                           │
│ Expires: 2024-04-15 (30 days left)  │
│ Reset: Daily                        │
└─────────────────────────────────────┘

══════════════════════════════════════════════════
Press Ctrl+C to exit | Auto-refresh: 10s
══════════════════════════════════════════════════
```

---

## ✨ Features / 功能特色

| English | 中文 |
|---------|------|
| 🔄 **Real-time Monitoring** - Live token usage tracking with beautiful progress bars | 🔄 **即時監控** - 即時 Token 使用量追蹤，附帶美觀進度條 |
| 📊 **Rich UI** - Beautiful tables, panels, and visualizations | 📊 **豐富 UI** - 美觀的表格、面板和視覺化 |
| 🎨 **Multi Themes** - Auto, Light, Dark, Classic | 🎨 **多主題** - 自動、亮色、暗色、經典 |
| 🌍 **Multi-Provider** - Moonshot CN/Global usage queries, plus Kimi Code connection/auth detection | 🌍 **多提供商** - Moonshot 中國/全球用量查詢，並支援 Kimi Code 連線與認證偵測 |
| ⏰ **Expiration Alerts** - Track plan expiry and days remaining | ⏰ **到期提醒** - 追蹤方案到期日和剩餘天數 |
| 💰 **Cost Tracking** - Monitor your API spending | 💰 **成本追蹤** - 監控 API 支出 |

---

## ⚠️ Important Note / 重要說明

### Kimi Code Support Status / Kimi Code 支援狀態

**Kimi CLI Usage Monitor** can detect OAuth authentication from `kimi-cli`, which connects to the **Kimi Code API** (`api.kimi.com/coding/v1`).

**Kimi CLI Usage Monitor** 可偵測 `kimi-cli` 的 OAuth 認證；`kimi-cli` 連接的是 **Kimi Code API** (`api.kimi.com/coding/v1`)。

> ⚠️ **The current version of this tool does not implement Kimi Code usage queries.**<br>
> ⚠️ **本工具目前版本尚未實作 Kimi Code 用量查詢。**

The usage fetcher in `src/kimi_monitor/api.py` currently calls `/users/me` and expects Moonshot-shaped quota fields. That request path does not retrieve the Kimi Code subscription usage data this tool expects. This is an implementation gap in this repository, not proof that the Kimi Code platform lacks a usage API.

`src/kimi_monitor/api.py` 的用量抓取流程目前會呼叫 `/users/me`，並預期 Moonshot 格式的配額欄位。該請求路徑無法取得本工具預期的 Kimi Code 訂閱用量。這是本 repo 尚未實作造成的限制，不代表 Kimi Code 平台沒有用量 API。

Upstream `kimi-cli` added a `/usage` command in [PR #487](https://github.com/MoonshotAI/kimi-cli/pull/487); its implementation fetches `GET https://api.kimi.com/coding/v1/usages`. This repository has not implemented that endpoint yet, so switching credentials will not make Kimi Code usage appear here.

上游 `kimi-cli` 在 [PR #487](https://github.com/MoonshotAI/kimi-cli/pull/487) 新增 `/usage` 指令，其實作會呼叫 `GET https://api.kimi.com/coding/v1/usages`。本 repo 尚未實作該端點，因此更換憑證並不會讓本工具顯示 Kimi Code 用量。

### To View Your Usage / 查看使用量方式

| Method / 方式 | URL or command / URL 或指令 | Description |
|--------------|-----|-------------|
| Moonshot Web Console / Moonshot 網頁控制台 | https://platform.moonshot.cn/console/account | View Moonshot balance & usage / 查看 Moonshot 餘額與使用 |
| Moonshot API Key / Moonshot API 金鑰 | Set `MOONSHOT_API_KEY` | Use Moonshot API directly / 直接使用 Moonshot API |
| Kimi Code / Kimi Code | Run `/usage` inside upstream `kimi-cli` / 在上游 `kimi-cli` 內執行 `/usage` | View Kimi Code usage until this tool implements `/usages` / 在本工具實作 `/usages` 前查看 Kimi Code 用量 |

---

## 🚀 Installation / 安裝

### Requirements / 需求

- Python 3.9 or newer / Python 3.9 或以上
- A Moonshot API key for usage queries / 查詢用量需要 Moonshot API 金鑰

### From Source (current recommended method) / 從原始碼安裝（目前建議方式）

```bash
git clone https://github.com/tboydar/kimi-usage-monitor.git
cd kimi-usage-monitor
python3 -m venv .venv
. .venv/bin/activate
python -m pip install .
kimi-monitor --version
```

For development / 開發用途：

```bash
pip install -e ".[dev]"
```

The commands above use a POSIX shell and install the local checkout in a virtual environment. `--version` checks the entry point without contacting a provider.

以上指令適用於 POSIX shell，會在虛擬環境中安裝本機版本。`--version` 可離線確認安裝結果。

---

## 📖 Quick Start / 快速開始

### 1. Set an API key / 設定 API 金鑰

Use a secret manager to set `MOONSHOT_API_KEY` or enter it in Bash without storing the value in your command history. If both variables are set, `KIMI_API_KEY` takes precedence.

可由密碼管理器提供 `MOONSHOT_API_KEY`，或在 Bash 執行下列指令後再輸入金鑰，避免金鑰出現在命令紀錄。同時設定兩者時，`KIMI_API_KEY` 的優先順序較高。

```bash
read -r -s -p "Moonshot API key: " MOONSHOT_API_KEY
printf '\n'
export MOONSHOT_API_KEY
```

### 2. Check once, then monitor / 先單次查詢再啟動監控

```bash
kimi-monitor --once
kimi-monitor
```

Press `Ctrl+C` to stop. Use `unset MOONSHOT_API_KEY` when finished. Check the saved `base_url` before switching providers. Only use trusted endpoints because they receive the authorization header.

按 `Ctrl+C` 停止。用完可執行 `unset MOONSHOT_API_KEY` 清除本次設定。切換服務前先確認已儲存的 `base_url`，請只使用可信任的端點，因為請求會附帶認證標頭。

---

## 📚 Usage / 使用方式

### Command Aliases / 命令別名

```bash
kimi-monitor      # Full command / 完整命令
kimi-usage        # Alternative / 替代命令
km                # Shortest alias / 最短別名
```

### Basic Options / 基本選項

```bash
# Use Moonshot Global endpoint / 使用 Moonshot Global 端點
kimi-monitor --provider moonshot-global

# Dark theme / 暗色主題
kimi-monitor --theme dark

# Faster refresh (5 seconds) / 更快重新整理 (5秒)
kimi-monitor --refresh-rate 5

# Run once and exit / 執行一次後退出
kimi-monitor --once

# Check local Kimi CLI authentication / 檢查本機認證，無法查詢 Kimi Code 用量
kimi-monitor --check-kimicli
```

### More Options / 更多選項

| Option / 選項 | Description / 說明 |
|---------------|--------------------|
| `--refresh-per-second HZ` | UI redraw rate (`0.1`-`20.0`, default `0.75`) / UI 重繪頻率（`0.1`-`20.0`，預設 `0.75`） |
| `--base-url URL` | Override API base URL / 覆寫 API base URL |
| `--no-cost` | Hide cost estimates / 隱藏成本估算 |
| `--log-level LEVEL` | `DEBUG` to `CRITICAL` / `DEBUG` 到 `CRITICAL` |
| `--log-file PATH` | Write logs to a file / 將 log 寫入檔案 |
| `--clear` | Delete saved configuration and exit / 刪除已儲存設定後離開 |
| `-v`, `--version` | Show version / 顯示版本 |
| `--check-kimicli` | Inspect local kimi-cli installation/auth / 檢查本機 kimi-cli 安裝與認證狀態 |

> Note / 注意：`--plan`, `--custom-limit`, `--view`, `--timezone`, `--time-format`, and `--no-predictions` are accepted by the current CLI, but the monitor/UI does not consume them yet. They currently do not change rendering or quota calculations.<br>
> 注意：目前 CLI 接受 `--plan`、`--custom-limit`、`--view`、`--timezone`、`--time-format` 與 `--no-predictions`，但 monitor/UI 尚未使用這些值；它們目前不會改變顯示或配額計算。

### Accepted Plan Values / 可接受的方案值

The CLI accepts these values for `--plan`, but the current version only stores the selection in `Config`; usage limits and plan display still depend on API response data.

CLI 的 `--plan` 接受以下值，但目前版本只會將選擇存入 `Config`；用量上限與方案顯示仍取決於 API 回應資料。

| Plan | Description (EN) | 說明 (中文) |
|------|------------------|-------------|
| `free` | Free tier | 免費方案 |
| `pro` | Pro subscription | 專業版訂閱 |
| `max5` | Max5 subscription | Max5 訂閱 |
| `max20` | Max20 subscription | Max20 訂閱 |
| `custom` | Custom limits | 自訂限制 |

### Provider Options / 提供商選項

| Provider | Endpoint | Description |
|----------|----------|-------------|
| `moonshot` | https://api.moonshot.cn/v1 | China endpoint / 中國端點 |
| `moonshot-global` | https://api.moonshot.ai/v1 | Global endpoint / 全球端點 |
| `kimicode` | https://api.kimi.com/coding/v1 | Usage query not implemented in this tool / 本工具尚未實作用量查詢 |

`--base-url` takes precedence over the saved `base_url`. Both take precedence over `--provider` when the CLI selects the endpoint for a Moonshot API key. Never include credentials in a URL.

使用 Moonshot API 金鑰時，端點設定依序採用 `--base-url`、已儲存的 `base_url`、`--provider`。請勿在網址中加入憑證。

### Configuration File / 設定檔

When the monitor starts, the CLI writes non-secret preferences to `~/.kimi-monitor/config.json`. API keys are explicitly excluded. Delete the file with `kimi-monitor --clear`.

監控工具啟動時，CLI 會將非機密偏好寫入 `~/.kimi-monitor/config.json`，API 金鑰會明確排除。可用 `kimi-monitor --clear` 刪除此檔案。

Example / 範例：

```json
{
  "base_url": "https://api.moonshot.cn/v1",
  "refresh_rate": 10,
  "refresh_per_second": 0.75,
  "theme": "dark",
  "timezone": "Asia/Taipei",
  "time_format": "24h",
  "plan": "pro",
  "custom_limit": null,
  "show_cost": true,
  "show_predictions": true,
  "log_level": "INFO",
  "log_file": null
}
```

This file is a preference cache rather than the primary configuration mechanism. In the current version, only `base_url`, `theme`, `timezone`, `time_format`, `custom_limit`, and `log_file` can be read back; use CLI options for everything else.

此檔案是偏好快取，不是主要設定機制。目前版本只會讀回 `base_url`、`theme`、`timezone`、`time_format`、`custom_limit` 與 `log_file`；其他項目請使用 CLI 選項。

---

## 🎨 Themes / 主題

```bash
# Auto-detect (default) / 自動偵測 (預設)
kimi-monitor --theme auto

# Light theme / 亮色主題
kimi-monitor --theme light

# Dark theme / 暗色主題
kimi-monitor --theme dark

# Classic terminal colors / 經典終端顏色
kimi-monitor --theme classic
```

---

## Quota boundaries / 額度警示的邊界

For a total quota of 100, compare these four synthetic readings with the [`UsageData` model](https://github.com/tboydar/kimi-usage-monitor/blob/cbb2fcde7a1dfea239c0f4c84b453ae96d8d0a7c/src/kimi_monitor/models.py). The status uses the unrounded percentage remaining, calculated from `used_quota` and `total_quota`.

| Used / 已用 | Remaining / 剩餘 | `status` |
| --- | --- | --- |
| 70 | 30% | `healthy` |
| 71 | 29% | `warning` |
| 90 | 10% | `warning` |
| 91 | 9% | `critical` |

模型用「小於」判斷門檻，所以剩 10% 時仍屬警告。若 `total_quota` 為零或負數，模型會回傳 0% 已用、100% 剩餘。遇到這個組合，應先確認總額度是否取得成功，再判讀 `healthy`。

---

## 🛠️ Development / 開發

### Setup Development Environment / 設定開發環境

```bash
git clone https://github.com/tboydar/kimi-usage-monitor.git
cd kimi-usage-monitor
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -e ".[dev]"
```

### Run Tests / 執行測試

The CLI tests use temporary settings and synthetic credentials. They check that saved preferences and status output omit the API key and OAuth token.

CLI 測試使用暫存設定和模擬憑證，確認偏好設定不會保存 API 金鑰，狀態輸出也不會顯示 OAuth 權杖。

```bash
python -m pytest
```

### Code Formatting / 程式碼格式化

```bash
black src/
ruff check src/
```

---

## 🏗️ Architecture / 架構

### System Architecture / 系統架構

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#667eea', 'primaryTextColor': '#fff', 'primaryBorderColor': '#764ba2', 'lineColor': '#a78bfa', 'secondaryColor': '#4c1d95', 'tertiaryColor': '#1e1b4b'}}}%%
graph TB
    subgraph User["👤 User / 使用者"]
        CLI["Terminal / 終端機"]
    end
    
    subgraph Monitor["🖥️ Kimi Monitor / 監控器"]
        CLI_APP[CLI Application<br/>CLI 應用程式]
        CONFIG[Config / 設定]
        
        subgraph Core["Core Components / 核心組件"]
            API_CLIENT[API Client<br/>API 客戶端]
            MODELS[Data Models<br/>資料模型]
            UI[Rich UI / 豐富介面]
            MONITOR[Monitor Engine<br/>監控引擎]
        end
    end
    
    subgraph Providers["🌐 API Providers / API 提供商"]
        MOONSHOT_CN[Moonshot CN<br/>api.moonshot.cn]
        MOONSHOT_GLOBAL[Moonshot Global<br/>api.moonshot.ai]
        KIMICODE[Kimi Code<br/>api.kimi.com]
    end
    
    CLI --> CLI_APP
    CLI_APP --> CONFIG
    CLI_APP --> Core
    MONITOR --> API_CLIENT
    API_CLIENT --> MODELS
    MODELS --> UI
    
    API_CLIENT --> MOONSHOT_CN
    API_CLIENT --> MOONSHOT_GLOBAL
    API_CLIENT --> KIMICODE
    
    style User fill:#1e293b,stroke:#64748b,color:#fff
    style Monitor fill:#0f172a,stroke:#3b82f6,color:#fff
    style Core fill:#1e1b4b,stroke:#a78bfa,color:#fff
    style Providers fill:#14532d,stroke:#22c55e,color:#fff
```

### Data Flow / 資料流

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#667eea', 'primaryTextColor': '#fff', 'primaryBorderColor': '#764ba2', 'lineColor': '#a78bfa'}}}%%
sequenceDiagram
    autonumber
    participant U as User / 使用者
    participant C as CLI
    participant M as Monitor Engine<br/>監控引擎
    participant A as API Client<br/>API 客戶端
    participant K as Kimi API
    
    U->>C: Execute Command<br/>執行命令
    C->>M: Start Monitoring<br/>開始監控
    
    loop Every N Seconds<br/>每 N 秒
        M->>A: Request Usage Data<br/>請求用量資料
        A->>K: HTTP GET /users/me
        K-->>A: JSON Response<br/>JSON 回應
        A-->>M: UsageData Object<br/>UsageData 物件
        M->>M: Update Display<br/>更新顯示
    end
    
    U->>C: Ctrl+C
    C->>M: Stop Monitoring<br/>停止監控
    M-->>U: Goodbye!
```

### Class Diagram / 類別圖

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#667eea', 'primaryTextColor': '#fff', 'primaryBorderColor': '#764ba2'}}}%%
classDiagram
    class Config {
        +str api_key
        +str base_url
        +int refresh_rate
        +str theme
        +str plan
        +bool show_cost
        +validate_api_key()
    }
    
    class UsageData {
        +int total_quota
        +int used_quota
        +int remaining_quota
        +datetime expires_at
        +str plan
        +float usage_percentage()
        +str status()
        +int days_until_expiry()
    }
    
    class KimiAPI {
        -str api_key
        -str base_url
        +get_usage() UsageData
        +get_balance() dict
        +get_models() list
        +test_connection() bool
    }
    
    class KimiMonitor {
        -Config config
        -KimiAPI api
        -KimiUI ui
        +run()
        +run_once() UsageData
        -fetch_data() UsageData
    }
    
    class KimiUI {
        -Console console
        +create_progress_bar() Progress
        +create_usage_table() Table
        +create_plan_info() Panel
        +print_error(message)
        +print_success(message)
    }
    
    Config --> KimiMonitor : uses
    Config --> KimiAPI : uses
    KimiMonitor --> KimiAPI : uses
    KimiMonitor --> KimiUI : uses
    KimiAPI --> UsageData : returns
    KimiUI --> UsageData : displays
```

---

## 📁 Project Structure / 專案結構

```
kimi-usage-monitor/
├── src/kimi_monitor/         # Main package / 主程式包
│   ├── __init__.py          # Package metadata and exports / 套件資訊與匯出
│   ├── __main__.py          # python -m entry point / python -m 入口
│   ├── cli.py               # CLI entry / CLI 入口
│   ├── kimicli_auth.py      # kimi-cli auth detection / kimi-cli 認證偵測
│   ├── models.py            # Data models / 資料模型
│   ├── api.py               # API client / API 客戶端
│   ├── ui.py                # Rich UI / 豐富 UI
│   └── monitor.py           # Monitor engine / 監控引擎
├── tests/                    # Tests / 測試
├── .github/workflows/        # CI and release workflows / CI 與發布工作流程
├── install.sh                # Convenience installer / 便利安裝腳本
├── GITHUB_SETUP.md           # GitHub/PyPI setup guide / GitHub 與 PyPI 設定指南
├── SETUP_GITHUB_REPO.md      # Repo-specific setup notes / 此 repo 的設定筆記
├── LICENSE                   # MIT license / MIT 授權
├── pyproject.toml            # Project config / 專案設定
└── README.md                 # This file / 本文件
```

---

## 🔄 CI/CD Pipeline / 持續整合與部署

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#667eea', 'primaryTextColor': '#fff', 'primaryBorderColor': '#764ba2', 'lineColor': '#a78bfa'}}}%%
graph LR
    subgraph Dev["Development / 開發"]
        CODE[Write Code<br/>撰寫程式碼]
        TEST[Run Tests<br/>執行測試]
        LINT[Code Linting<br/>程式碼檢查]
    end
    
    subgraph GitHub["GitHub Actions"]
        CI[CI Workflow<br/>CI 工作流程]
        BUILD[Build Package<br/>建置套件]
        RELEASE[Release<br/>發布]
    end
    
    subgraph PyPI["PyPI Registry"]
        PKG[Package Published<br/>套件發布]
    end
    
    CODE --> TEST
    TEST --> LINT
    LINT -->|Push to Main| CI
    CI -->|Tag Created| BUILD
    BUILD --> RELEASE
    RELEASE -->|Upload| PKG
    
    style Dev fill:#1e293b,stroke:#64748b,color:#fff
    style GitHub fill:#0f172a,stroke:#3b82f6,color:#fff
    style PyPI fill:#14532d,stroke:#22c55e,color:#fff
```

---

## 🎯 Usage Status Flow / 使用狀態流程

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#22c55e', 'primaryTextColor': '#fff', 'primaryBorderColor': '#16a34a', 'lineColor': '#86efac'}}}%%
stateDiagram-v2
    [*] --> Healthy : Start Monitor<br/>開始監控
    
    Healthy : 🟢 Healthy / 健康
    Healthy : Remaining > 30%
    
    Warning : 🟡 Warning / 警告
    Warning : Remaining 10-30%
    
    Critical : 🔴 Critical / 危急
    Critical : Remaining < 10%
    
    Expired : ⚫ Expired / 過期
    Expired : Quota = 0
    
    Healthy --> Warning : Usage > 70%
    Warning --> Critical : Usage > 90%
    Critical --> Expired : Quota Depleted
    Warning --> Healthy : Quota Reset
    Critical --> Healthy : Quota Reset
    Expired --> Healthy : Quota Reset
```

---

## 🧪 Test Matrix / 測試矩陣

The diagram lists intended test targets. See the actual run logs for verified platforms.

下圖列出預計涵蓋的環境，實際通過的平台以測試紀錄為準。

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#667eea', 'primaryTextColor': '#fff', 'primaryBorderColor': '#764ba2'}}}%%
graph TD
    subgraph OS["Operating Systems / 作業系統"]
        UBUNTU[🐧 Ubuntu]
        MACOS[🍎 macOS]
        WINDOWS[🪟 Windows]
    end
    
    subgraph Python["Python Versions / Python 版本"]
        PY39[3.9]
        PY310[3.10]
        PY311[3.11]
        PY312[3.12]
        PY313[3.13]
    end
    
    subgraph Tests["Test Types / 測試類型"]
        UNIT[Unit Tests<br/>單元測試]
        INTEGRATION[Integration Tests<br/>整合測試]
        LINT[Linting<br/>程式碼檢查]
    end
    
    UBUNTU --> Python
    MACOS --> Python
    WINDOWS --> Python
    
    PY39 --> Tests
    PY310 --> Tests
    PY311 --> Tests
    PY312 --> Tests
    PY313 --> Tests
    
    style OS fill:#1e293b,stroke:#64748b,color:#fff
    style Python fill:#0f172a,stroke:#3b82f6,color:#fff
    style Tests fill:#14532d,stroke:#22c55e,color:#fff
```

---

## ❓ FAQ / 常見問題

### Why do I see “No API key found”? / 為什麼看到「找不到 API 金鑰」？

Set `MOONSHOT_API_KEY` or `KIMI_API_KEY`, or log in with `kimi login` so local OAuth credentials can be detected.

請設定 `MOONSHOT_API_KEY` 或 `KIMI_API_KEY`，或透過 `kimi login` 登入，讓工具偵測本機 OAuth 憑證。

### Why is there no usage data with kimi-cli? / 為什麼使用 kimi-cli 時沒有用量資料？

The current version does not implement the Kimi Code `/usages` endpoint. Use upstream `kimi-cli`'s `/usage` command for Kimi Code, or use a Moonshot API key with this tool.

目前版本尚未實作 Kimi Code `/usages` 端點。查詢 Kimi Code 用量請使用上游 `kimi-cli` 的 `/usage` 指令；使用本工具查詢用量則請改用 Moonshot API 金鑰。

### How do I reset local preferences? / 如何重設本機偏好設定？

```bash
kimi-monitor --clear
```

### Can I use a custom API endpoint? / 可以使用自訂 API 端點嗎？

```bash
kimi-monitor --base-url "https://api.moonshot.ai/v1" --once
```

---

## 🤝 Contributing / 貢獻

Contributions are welcome! Please feel free to submit a Pull Request.

歡迎貢獻！請隨時提交 Pull Request。

1. Fork the repository / Fork 倉庫
2. Create your feature branch / 建立功能分支 (`git checkout -b feature/amazing-feature`)
3. Commit your changes / 提交變更 (`git commit -m 'Add amazing feature'`)
4. Push to the branch / 推送到分支 (`git push origin feature/amazing-feature`)
5. Open a Pull Request / 開啟 Pull Request

### Git Workflow / Git 工作流程

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#667eea', 'primaryTextColor': '#fff', 'primaryBorderColor': '#764ba2', 'lineColor': '#a78bfa'}}}%%
gitGraph
    commit
    branch develop
    checkout develop
    commit
    branch feature/auth
    checkout feature/auth
    commit
    commit
    checkout develop
    merge feature/auth
    branch feature/ui
    checkout feature/ui
    commit
    checkout develop
    merge feature/ui
    checkout main
    merge develop tag: "v1.0.0"
    commit
```

---

## 📄 License / 授權

This project is licensed under the MIT License.

本專案採用 MIT 授權。

See [LICENSE](LICENSE) file for details.

---

## 📅 Roadmap / 路線圖

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#667eea', 'primaryTextColor': '#fff', 'primaryBorderColor': '#764ba2', 'lineColor': '#a78bfa'}}}%%
timeline
    title Project Roadmap / 專案路線圖
    
    section v1.0
        Basic Monitoring : CLI Interface
                         : Real-time Display
                         : Multi-provider Support
                         
    section v1.1
        Enhanced UI : Better Progress Bars
                    : Color Themes
                    : Export Data
                    
    section v1.2
        Analytics : Historical Charts
                  : Usage Predictions
                  : Cost Analysis
                  
    section v2.0
        Advanced : Web Dashboard
                 : Notifications
                 : Multi-account
                 : API Rate Limiting
```

### Feature Matrix / 功能矩陣

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#22c55e', 'primaryTextColor': '#fff', 'primaryBorderColor': '#16a34a'}}}%%
graph LR
    subgraph Core["✅ Core Features / 核心功能"]
        direction TB
        F1[Real-time Monitoring]
        F2[Multi-provider Support]
        F3[Rich UI]
        F4[Bilingual Support]
    end
    
    subgraph Planned["🚧 Planned / 計畫中"]
        direction TB
        P1[Web Dashboard]
        P2[Usage Predictions]
        P3[Mobile App]
        P4[Slack Integration]
    end
    
    subgraph Ideas["💡 Ideas / 想法"]
        direction TB
        I1[AI Insights]
        I2[Team Collaboration]
        I3[Custom Alerts]
    end
    
    Core --> Planned --> Ideas
    
    style Core fill:#14532d,stroke:#22c55e,color:#fff
    style Planned fill:#713f12,stroke:#eab308,color:#fff
    style Ideas fill:#1e293b,stroke:#64748b,color:#fff
```

---

## 🙏 Acknowledgments / 致謝

- Inspired by [Claude-Code-Usage-Monitor](https://github.com/Maciek-roboblog/Claude-Code-Usage-Monitor)
- Built with [Rich](https://github.com/Textualize/rich) for beautiful terminal UI
- Uses [Click](https://github.com/pallets/click) for CLI interface

---

## 🔗 Links / 連結

- [Kimi Platform](https://platform.moonshot.cn)
- [Kimi Code](https://www.kimi.com/code)
- [Upstream kimi-cli](https://github.com/MoonshotAI/kimi-cli)
- [API Documentation](https://platform.moonshot.cn/docs)

---

<p align="center">
  Made with ❤️ for the Kimi AI community<br>
  為 Kimi AI 社群用心製作
</p>
