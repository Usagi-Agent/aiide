# AI-IDE 官方資源

[AI-IDE](https://apps.apple.com/app/id6752530533) 的官方預設來源。裡面是可以直接在 App 裡瀏覽並安裝的分享檔。

在 App 中：**設定 → 分享資源**。這個來源預設就在清單裡，也可以移除——它是起點，不是守門員。

> **想開自己的分享來源？** 完整規格在 **[FORMAT.md](FORMAT.md)**：照著它做出來的 repo，AI-IDE 就讀得到。不需要註冊、不需要通過我們這一關。

## 內容

| 目錄 | 型別 | 副檔名 |
|---|---|---|
| `prompts/` | Prompt 庫的指令 | `.aiide-prompt` |
| `styles/` | 文件匯出風格範本 | `.aiide-style` |
| `kb/` | KB 庫條目包 | `.aiide-kb` |
| `environments/` | 工作環境範例（指令＋資料檔＋預填對話打包成一鍵載入連結） | Markdown |

App 1.17.0 起還多了幾種，這個 repo 目前還沒有放，但格式都已經定案（見 [FORMAT.md](FORMAT.md) §4.6–4.10a）：品牌套件 `.aiide-brand`、匯出樣板 `.aiide-pdf` / `.aiide-word` / `.aiide-excel` / `.aiide-slides`、閱讀外觀 `.aiide-reading`、工作 `.aiide-task`（它會把自己用到的指令與 KB 條目一起帶走）、腳本 `.aiide-script`（它會把自己讀取的檔案一起帶走）、Provider 設定 `.aiide-profile`。1.21.0 再加簡報手冊 `.aiide-handbook`（§4.10b），1.26.0 再加簡報風格 `.aiide-design`（§4.10c）。**每一種、每個風格欄位從哪一版開始，以及怎麼發佈才不影響舊版 App，見 FORMAT.md §2.4。**

`aiide-index.v2.json` 與 `aiide-index.json` 是索引：有它，App 掃描這個 repo 時就不必逐檔抓 manifest，**而且只看索引列出的項目**。1.21.0 起讀 `aiide-index.v2.json`（列全部），1.15–1.20 只讀 `aiide-index.json`（只列它們讀得懂的），這就是新舊版本互不影響的方式（FORMAT.md §2.4）。舊索引不能刪、不能是空的。

## 檔案格式

每一種都帶同一份 manifest（`format` / `type` / `id` / `version` / `title` / `summary` / `author` / `license` / `appMinVersion`）。這個 repo 目前放的三種：

- **`.aiide-prompt`** — Markdown。manifest 放在**第一個** `---` front matter 區塊，指令內文原封不動接在後面。因此一個自己就有 front matter 的 prompt（例如宣告 `requires:` 的）會成為第二個區塊而完好無損。**一個檔案恰好一個指令。**
- **`.aiide-style`** — JSON，頂層是 manifest，`styles` 陣列裡每一則帶 `field`（`refine` / `illustration` / `slideImage`）、`title`、`body`。
- **`.aiide-kb`** — zip，含 `manifest.json` 與 `entries/*.md`，每個條目一個 Markdown 檔（front matter 放 title / summary / tags / origin）。

其餘六種（品牌套件、四種匯出樣板、閱讀外觀）的格式見 [FORMAT.md](FORMAT.md) §4.6–4.8。樣板類會**內嵌它用到的品牌套件**，因為 UUID 在別人的裝置上什麼都指不到。

副檔名可以被改，所以判斷一律以檔案內容與 manifest 的 `type` 為準。

**多語版本**：同一個 `id`、不同的 `lang`（`zh-Hant` / `zh-Hans` / `en`），檔名帶語言後綴當慣例。App 會把它們收成一列，顯示讀者語言的那一版。見 [FORMAT.md](FORMAT.md) §4.12。

## 工作環境（environments/）

「工作環境」是把 **Prompt 指令 + 資料檔 + 預填對話** 打包成一條 `aiide://import` deep link，讓使用者針對某種工作一鍵把 AI-IDE 變成對的狀態。`environments/` 裡是官方範例，每個環境的 README 都說明「由哪些零件組成、怎麼改成自己的」。自建方法見 [environments/README.md](environments/README.md)。

## 投稿

歡迎 PR。請確認：

1. **授權欄位是真的。** 從別處取得的書籍、報告、付費資料或公司內部文件**不能**放進來——KB 這一類尤其要小心。
2. **沒有可執行內容**：沒有腳本、沒有巨集、沒有會自動請求的外部網址。
3. `id` 用 `<你的名字>.<項目名>` 的形式，改內容時記得升 `version`。
4. 如果你動了任何 `.aiide-*` 檔案，重新產生兩份索引（`python3 tools/aiide-index.py .`；新版上架後加 `--released <版本>`）。

Prompt 的內文會進入使用者之後每一輪對話的最前面，所以 App 在安裝前一定會把全文顯示給使用者看，而且一次只裝一個。請假設每一個字都會被讀到。

## 授權

程式碼與索引依 [MIT](LICENSE)。各項目的授權以各自 manifest 的 `license` 欄位為準；`environments/` 下的說明文件與範例資料檔依 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。
