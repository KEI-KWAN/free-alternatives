# free-alternatives

[English](README.md) | [日本語](README.ja.md) | 繁體中文

這是一個 AI 代理技能。輸入工具名稱或應用程式類型，它就會在 GitHub 尋找免費替代品，並以比較表列出。對於您感興趣的工具，它也可以檢查程式碼和已知漏洞，並為您安裝。

## 使用方法

| 目的 | 輸入 |
|---|---|
| 尋找免費替代品 | `/free-alternatives Notion` |
| 用文字加入需求 | `/free-alternatives Notion Win11 離線` |
| 只顯示商業使用也免費的工具 | `/free-alternatives Notion -b` |
| 更改顯示數量（預設最多 5 個） | `/free-alternatives Notion 8` |
| 檢查一個工具的程式碼、追蹤和已知漏洞 | `/free-alternatives BleachBit -d` |
| 安裝應用程式、代理技能、MCP（Model Context Protocol）伺服器或外掛程式 | `/free-alternatives BleachBit -install` |
| 說明 | `/free-alternatives -h` |

在同一個對話使用過一次後，只要加上參數，就可以省略指令，例如 `BleachBit -d`。您也可以使用最近一個比較表的編號，例如 `1 -d` 或 `2 -install`。開啟新對話時，請再次由 `/free-alternatives` 開始。

### 使用 `-install` 安裝

代理會先檢查您是否已有該工具，然後閱讀其 GitHub README 的安裝步驟，進行安裝並驗證結果。您也可以用 GitHub 網址代替工具名稱。

如果需要您選擇、需要先安裝其他工具，或步驟需要您批准（例如管理員權限或覆寫設定），代理會列出選項並等候您回覆。API 金鑰和密碼由您自行輸入，不會在對話中索取。

## 挑選標準

- 個人使用免費，核心功能沒有時間限制
- 有 1,000 顆星或以上，或在過去 12 個月內推出並且急速上升
- 排除有惡意軟件報告、預設開啟第三方追蹤，或有嚴重漏洞未修正的工具

比較表不會檢查程式碼。安裝工具前，請先執行 `-d`。

## 安裝

### Claude Code

```bash
git clone https://github.com/KEI-KWAN/free-alternatives.git
mkdir -p ~/.claude/skills
cp -r free-alternatives/skills/free-alternatives ~/.claude/skills/
```

### Claude 應用程式

將 `skills/free-alternatives` 資料夾壓縮成 ZIP 檔案，然後在技能設定畫面上載。

### 其他 AI 代理

本技能使用通用的 `SKILL.md` 格式，因此也可以安裝到 Codex、Cursor、Gemini CLI 和 GitHub Copilot 等代理。安裝 Node.js 後執行：

```bash
npx skills add KEI-KWAN/free-alternatives
```

您也可以將 `skills/free-alternatives` 資料夾複製到所用代理的技能資料夾。

| 代理 | 首次輸入 |
|---|---|
| Claude Code、Cursor | `/free-alternatives Notion` |
| Codex | `$free-alternatives Notion` |
| 其他 | 用文字要求：「用 free-alternatives 尋找 Notion 的替代品」 |

## 系統需求

- 可以執行終端機指令和搜尋網絡的 AI 代理
- Bash 殼層。在 Windows 上，請使用 Git Bash 或 WSL（Windows Subsystem for Linux，Windows 上的 Linux 環境）
- `gh`：已登入的 GitHub CLI（Command Line Interface，命令列介面）。如果沒有，技能會改用網絡搜尋
- `curl`
- 使用 `-d` 時：`git` 和 `rg`（ripgrep）
- 使用 `-install` 時：該工具本身所需的項目。如有欠缺，會在安裝前列出

## 注意事項

- `-d` 是只讀取原始碼的靜態檢查，並非完整審計，也不包括已發佈的安裝檔和依賴套件。
- `-install` 不會執行完整的 `-d` 檢查。對於不熟悉的工具，請先執行 `-d`。
- 結果由 AI（Artificial Intelligence，人工智能）產生。採用工具前，請同時查閱官方資料。

## 授權

[MIT](LICENSE)
