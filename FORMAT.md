# AI-IDE 分享來源格式規格

**格式版本：`format: 1`**　　對應 App 版本：1.15.0 以上；各型別與欄位各自的最低版本，以及怎麼讓舊版 App 不受影響，見 **§2.4**

把你的 repo 做成 AI-IDE 可以讀的分享來源。沒有註冊、沒有審核、沒有中央伺服器——使用者在 App 裡貼上你的 repo 網址就能看到你放的東西。

在 App 中：**設定 → 分享資源 → 新增來源…**，貼上 `https://github.com/你的帳號/你的repo`。

這份文件是完整規格：照著它做出來的檔案，AI-IDE 讀得到。文件裡凡是寫「會 / 不會 / 上限」的地方，都對應程式裡真實存在的判斷，不是建議。

---

## 目錄

| | |
|---|---|
| [§1](#1-最小可行範例) | 最小可行範例 |
| [§2](#2-掃描器實際上怎麼找檔案) | 掃描器實際上怎麼找檔案（含快取、上限、可貼的網址形式） |
| [§2.4](#24-版本相容舊版-app-會看到什麼) | **版本相容：舊版 App 會看到什麼、怎麼發佈新型別** |
| [§3](#3-建議的資料夾結構) | 建議的資料夾結構 |
| [§4](#4-十三種檔案格式) | manifest 與十三種檔案格式（含編碼規則、YAML 子集、`version` / `lang` / `example`） |
| [§5](#5-aiide-indexjson選用但請放) | `aiide-index.json` 與 `aiide-index.v2.json` |
| [§5a](#5a-environments--工作環境慣例非格式) | `environments/` 工作環境慣例 |
| [§6](#6-網頁也可以當來源) | 網頁來源 |
| [§6a](#6a-一鍵安裝連結) | 一鍵安裝連結 |
| [§7](#7-分享者請遵守的三件事) | 分享者請遵守的三件事 |
| [§8](#8-推上去前的檢查清單) | 檢查清單 |
| [§9](#9-疑難排解) | 疑難排解 |
| [§10](#10-相容性承諾) | 相容性承諾 |
| [附錄 A](#附錄-a可直接複製的完整範例) | 可直接複製的完整範例 |

---

## 1. 最小可行範例

一個能被讀到的 repo，最少只需要一個檔案：

```
你的repo/
└── my-prompt.aiide-prompt
```

內容：

```
---
format: 1
type: prompt
title: 我的指令
---

你是一位……
```

推到 GitHub、把 repo 網址貼進 App，這個項目就會出現在瀏覽頁。就這樣。

實務上你會想再加 `id`、`version`、`license`、`author`（§4）。但硬性條件只有 `format` 和 `type` 兩個。

---

## 2. 掃描器實際上怎麼找檔案

這一段值得先讀，因為它會讓你少做很多不必要的事。

| | |
|---|---|
| **repo 必須是公開的** | 私有 repo 讀不到（App 不會要你的 token，見 §7） |
| **分支** | 預設試 `main`，再試 `master`。其他分支要使用者貼 `.../tree/分支名` 的網址 |
| **哪些檔案會被看到** | **有索引時只看索引列出的**（§5）；沒有索引時是**整個 repo、任何深度**，凡是副檔名符合的檔案 |
| **資料夾名稱** | **不影響掃描。** §3 的建議結構純粹是給人看的 |
| **一次掃描的上限** | 沒有索引時最多讀 200 個檔案；超過的部分會在畫面上明說「另有 N 個未讀取」 |
| **列表排序** | 依 `title` 排序（在地化比較）。你無法指定順序，也不需要用 `01-` 前綴去排 |
| **檔名可以用中文** | 路徑會正確編碼。限制只在 **帳號名與 repo 名**（見下方「可以貼的網址」） |

也就是說：**資料夾怎麼分是你的自由**，掃描器只看副檔名和檔案內容。

### 2.1 快取：推上去之後不會立刻出現

**掃描結果快取一小時。** 使用者在瀏覽頁按「重新整理」會強制重掃，但不按的話，你剛推的更新最久要一小時才會出現。App 也**不會在啟動時自動掃描**任何來源。

這不是為了省事：GitHub 對未登入的使用者是每小時 60 次查詢，而且**回 304 也照樣計費**——所以「只是看看有沒有變」並不便宜，不能放在計時器上。

你自己在測試時，記得按重新整理，不要以為沒生效。

### 2.2 可以貼的網址

以下每一種使用者貼進去都會被認成同一個 repo：

```
https://github.com/owner/repo
https://github.com/owner/repo.git
https://github.com/owner/repo/tree/main
https://github.com/owner/repo/tree/某分支          ← 指定分支的唯一方法
https://raw.githubusercontent.com/owner/repo/main/…
owner/repo
```

**`owner` 與 `repo` 只允許 `A-Z a-z 0-9 . _ -`。** 這是安全限制（這兩段字串會被組進我們去抓的網址），不是風格偏好。GitHub 本來就不允許其他字元，所以正常情況你不會遇到。

不是 GitHub 的網址，會被當成**網頁來源**處理（§6）。

### 2.3 副檔名

| 副檔名 | 內容 | 可安裝 | 格式見 |
|---|---|---|---|
| `.aiide-prompt` | 一個 Prompt 指令 | ✅ | §4.3 |
| `.aiide-style` | 一組 AI 寫法與風格範本（原名「文件匯出風格」） | ✅（部分 `field` 需要較新版本，§4.4） | §4.4 |
| `.aiide-kb` | 一包 KB 條目 | ✅ | §4.5 |
| `.aiide-brand` | 品牌套件（顏色、字體、標誌、封面底圖） | ✅ 1.17.0 起 | §4.6 |
| `.aiide-pdf` / `.aiide-word` / `.aiide-slides` | 匯出樣板（**內嵌它用到的品牌套件**） | ✅ 1.17.0 起 | §4.7 |
| `.aiide-excel` | Excel 匯出樣板（無相依） | ✅ 1.17.0 起 | §4.7 |
| `.aiide-reading` | 閱讀外觀（預覽的字體、行距、顏色） | ✅ 1.17.0 起 | §4.8 |
| `.aiide-task` | 工作（一組常用設定，**內嵌它用到的指令與 KB 條目**） | ✅ 1.17.0 起 | §4.9 |
| `.aiide-script` | 腳本（**內嵌它讀取的檔案**） | ✅ 1.17.0 起 | §4.10 |
| `.aiide-profile` | Provider 設定（不含金鑰） | ✅ 1.17.0 起 | §4.10a |
| `.aiide-handbook` | 簡報輸出手冊（版型、字級、給 AI 的守則） | ✅ **1.21.0** 起 | §4.10b |
| `.aiide-design` | 簡報風格（配色、氣氛、插圖與裝飾的寫法，可附一張母圖） | ✅ **1.26.0** 起 | §4.10c |

**舊版 App 不會因為新型別而出錯**：打不開的型別會被認出來並計數——使用者看到的是「3 個項目需要更新 App」，不是「這個來源好像沒東西」。1.17.0 起掃描器認的是 `aiide-` 這個**前綴**，所以未來新增的型別同樣會被算進去；1.15／1.16 只認得當時的三種副檔名，其他的直接看不到。但「不出錯」不等於「不受影響」——要讓舊版**完全看不到**新東西，照 §2.4 的方式發佈。

副檔名比對**不分大小寫**（`.AIIDE-PROMPT` 也讀得到），但請一律小寫。

**副檔名只用來找候選檔案，決定型別的是檔案內容的 `type` 欄位。** 一個被改名成 `.aiide-style` 的 KB 包會被拒絕，不會被當成風格安裝。

### 2.4 版本相容：舊版 App 會看到什麼

使用者不一定會更新 App。**一個來源要同時照顧 1.15 到最新版的每一個人**：新版讀得到新東西，舊版既不出錯、也不看到它打不開的東西。

#### 各型別與欄位從哪一版開始

| 內容 | 最低版本 |
|---|---|
| `.aiide-prompt`、`.aiide-kb`、`.aiide-style` | 1.15.0 |
| `.aiide-style` 的 `field`：`refine`、`illustration`、`slideImage` | 1.15.0 |
| `.aiide-brand`、`.aiide-pdf`／`-word`／`-excel`／`-slides`、`.aiide-reading`、`.aiide-task`、`.aiide-script`、`.aiide-profile` | 1.17.0 |
| `.aiide-style` 的 `field`：`reportRefine`、`organize`、`expand`、`researchPlan`、`researchWrite` | 1.20.0 |
| `.aiide-style` 的 `field`：`refine.proofread`、`refine.tone.formal`、`refine.tone.casual`、`refine.tone.executive`、`refine.condense.report`、`refine.condense.deck`、`refine.terms` | 1.21.0 |
| `.aiide-handbook` | 1.21.0 |
| `.aiide-design` | 1.26.0 |

（這份文件先前把 1.17.0 的那幾種寫成 1.16.0；以 App Store 的更新說明為準是 1.17.0。）

#### 舊版遇到新內容時

| 情況 | 1.15–1.16 | 1.17–1.20 | 1.21 以後 |
|---|---|---|---|
| 不認得的型別 | 有索引時算進「需要更新 App」；沒索引時看不到 | 算進「需要更新 App」 | 同左 |
| `.aiide-style` 混有不認得的 `field` | 那幾則略過，其他照裝 | 同左，並說明略過幾則 | 同左 |
| `.aiide-style` **全部**是不認得的 `field` | 「需要更新 App」 | **「讀不到這個檔案」——看起來像檔案壞了** | 依 `appMinVersion` 說「需要 AI-IDE x.y」 |
| `appMinVersion` 比 App 新 | **不檢查** | **不檢查** | 拒絕並說明需要哪一版 |

#### 兩份索引：讓舊版完全看不到新東西

App 掃描 GitHub 來源時**先讀索引，有索引就只看索引**（§5）——1.15 起每一版都是如此。所以：

| 索引 | 誰讀 | 列什麼 |
|---|---|---|
| `aiide-index.v2.json` | 1.21.0 起（優先讀它，沒有才讀舊的） | 全部項目，每一筆帶 `appMinVersion` |
| `aiide-index.json` | 1.15–1.20 只讀這一份 | 只列**需要 1.20 以下**、而且**不會被說成「讀不到」**的項目 |

兩份都由 `tools/aiide-index.py` 產生（§5），不要手寫。**`aiide-index.json` 永遠不能是空的或壞的**：1.17–1.20 讀不到它就會改成掃描整個 repo，新檔案就會被看見。工具在舊索引會是空的時候直接報錯。

代價：只用到 1.20 才有的 `field` 的風格檔，1.20 的使用者也看不到（1.17–1.19 會把它說成讀不到，舊索引無法只給 1.20 看）。要讓 1.20 看得到，在同一個檔案放至少一則 1.15 就有的 `field`。

#### 發佈規則

1. **`format` 永遠是 `1`**；既有的型別名、`field` 名不改、不刪。
2. **還沒上架的版本才有的東西，不要推上來**。工具以 `--released`（預設是 App Store 上最新的版本）把關，超過的直接報錯。
3. **`appMinVersion` 寫這個檔案實際需要的最低版本**（上表取最大值）。寫得比實際低，工具會報錯；1.21 起 App 用它判斷能不能開。
4. **需要 1.15 以上的東西，在 `summary` 寫明「需要 AI-IDE x.y 以上」**。1.20 以前不看 `appMinVersion`，`summary` 是它們在列表上唯一看得到的提醒；工具會提醒你。
5. **新版才有的內容放進自己的資料夾**（例如 `next/`），方便人看。隔離靠的是兩份索引，不是資料夾。
6. **使用者之間直接互傳的檔案**（AirDrop、一鍵安裝連結，§6a）不經過索引：舊版收到時照上表的方式反應。

---

## 3. 建議的資料夾結構

掃描器不在乎，但別人來看你的 repo 時會在乎：

```
你的repo/
├── README.md              ← 你是誰、這裡有什麼
├── LICENSE
├── aiide-index.json       ← 選用，但強烈建議（見 §5）
├── prompts/
│   ├── research-assistant.zh-Hant.aiide-prompt
│   └── doc-proofread.zh-Hant.aiide-prompt
├── styles/
│   └── deck-teaching.zh-Hant.aiide-style
├── kb/
│   └── my-guide.zh-Hant.aiide-kb
├── brands/
│   └── acme.zh-Hant.aiide-brand
├── templates/
│   ├── acme-report.zh-Hant.aiide-pdf
│   └── acme-deck.zh-Hant.aiide-slides
├── appearances/
│   └── night-reading.zh-Hant.aiide-reading
├── tasks/
│   └── weekly-proofread.zh-Hant.aiide-task
└── scripts/
    └── weekly-proofread.zh-Hant.aiide-script
```

檔名裡的 `.zh-Hant` 是給人看的慣例，見 §4.12。

---

## 4. 十三種檔案格式

### 4.0 所有檔案共通的規則

**編碼與行尾——這一條最容易踩到：**

| | |
|---|---|
| 編碼 | **UTF-8**。解不出 UTF-8 的檔案會被整個拒收。開頭的 BOM 會被自動去掉，**放了也讀得到**（但沒有理由放） |
| 行尾 | **LF（`\n`）**。純文字格式的 manifest 必須從檔案開頭起、正好是 `---` 加換行；**CRLF（`\r\n`）會讓整份 manifest 讀不到**，檔案就變成「不是一個有效的分享檔」 |
| 開頭 | `---` 之前不能有空行、空白或註解（BOM 除外） |

會讓你踩到的只有行尾。Windows 上編輯時請確認編輯器是 LF；`.gitattributes` 裡如果有 `* text=auto` 而你的工作目錄是 CRLF，推上去的內容通常仍是 LF（Git 會轉回來），但**直接用網頁介面貼上、或用會強制 CRLF 的工具產生**就會壞。不確定的話跑一次 §5 的檢查工具。

**其他共通規則：**

- **不認得的欄位一律忽略**，不會讓檔案失敗。你可以放自己的欄位，但別期待 App 會顯示它。
- `title` 也接受寫成 `name`（早期檔案的相容別名）。兩個都有時以 `title` 為準。
- 檔案大小上限見各型別；超過就整份拒收，不會截斷。

### 4.1 manifest 欄位（所有格式共用）

十一種檔案都帶同一份 **manifest**，欄位完全一致，只是放的位置不同（front matter／JSON 頂層／zip 裡的 `manifest.json`）。

| 欄位 | 型別 | 必填 | 說明 |
|---|---|---|---|
| `format` | 整數 | **是** | 一定是 `1`。這是「讀不讀得懂」的判斷，不是語意版本。比對**相等**，不是大小——寫 `2` 的檔案今天的 App 一律拒收 |
| `type` | 字串 | **是** | `prompt` / `style` / `kb` / `brand` / `pdfTemplate` / `wordTemplate` / `excelTemplate` / `slidesTemplate` / `reading`。必須和檔案實際內容相符 |
| `title` | 字串 | 建議 | 列表上顯示的名稱。缺了會退而求其次（見各型別） |
| `summary` | 字串 | 建議 | 一行說明，列表與安裝畫面都會顯示 |
| `author` | 字串 | 建議 | 你的名字。安裝畫面會顯示 |
| `license` | 字串 | **強烈建議** | 見 §7。安裝畫面會顯示；App 內匯出時這一欄是必填的 |
| `appMinVersion` | 字串 | 選填（建議寫） | 這個檔案需要的**最低 App 版本**，例如 `1.17.0`（§2.4 的表）。**1.21.0 起 App 會檢查**：比 App 新就拒絕並說明需要哪一版；1.20 以前的 App 不看它。沒寫等於不要求 |
| `id` | 字串 | **強烈建議** | `你的名字.項目名`，例如 `usagi.research-assistant`。見 §4.11 |
| `version` | 字串 | **強烈建議** | 改內容時**一定要升**。見 §4.11 |
| `count` | 整數 | 選填 | 包內項目數（`style` / `kb`）。純資訊，App 以實際解析結果為準 |
| `embeds` | 陣列 | 選填 | 這個檔案**一併帶了什麼**：`brandkit`、`pptx`。安裝畫面靠它先說「這個樣板會一併加入一個品牌套件」。App 匯出時會自動寫上；手寫檔案時請照實填（見 §4.7） |
| `lang` | 字串 | 建議 | 這個項目**寫給人看的語言**：`zh-Hant` / `zh-Hans` / `en`。見 §4.12 |
| `example` | 字串 | 選填 | 使用教學／範例頁面的 **https** 網址。見 §4.13 |

缺少 `title` / `author` / `license` 不會讓檔案被拒收——**只有 `format` 與 `type` 是硬性的**。

**使用者實際看得到什麼：** 列表上是 `title`、`summary`、型別、語言徽章、以及「已安裝／有新版」狀態；點進去再加上 `author`、`license`、`version`、`example` 連結、以及**完整內容**。`id`、`format`、`appMinVersion`、`count` 不會顯示給使用者，它們是機制用的。

### 4.2 純文字格式支援的 YAML 子集

`.aiide-prompt` 的 manifest 和 `.aiide-kb` 的條目 front matter，用的是同一套**極小的 YAML 子集**。它不是 YAML 剖析器，請當成「一種長得像 YAML 的格式」來寫：

| 規則 | |
|---|---|
| 區塊界線 | 檔案開頭的 `---` 起，到**單獨一行正好是 `---`** 為止 |
| 只吃第一個區塊 | 後面再出現的 `---` 區塊完全不碰（§4.3 靠這一點） |
| 一行一欄位 | `key: value`，**以第一個冒號切開**。所以值裡可以有冒號 |
| 註解 | **只支援整行註解**（該行以 `#` 開頭）。**行尾註解不會被去掉**——`title: 甲  # 說明` 的值是 `甲  # 說明` |
| 重複的 key | 後面的蓋掉前面的 |
| 引號 | 只認**雙引號**。單引號會被當成值的一部分。雙引號裡可用 `\"` 與 `\\` |
| 何時要引號 | 值的首尾有空白，或值裡有 `: # [ ] { } " ,` 時 |
| 陣列 | 只支援單行 `tags: [a, b]`。**不支援 `- item` 的多行寫法** |
| 不支援 | 巢狀、多行字串（`\|` / `>`）、anchor、`null`／布林的特殊語意（一律當字串） |

沒有結尾 `---` 的話，整個檔案都被當成內文，manifest 讀不到 → 檔案被拒收。

### 4.3 `.aiide-prompt`（純文字）

Markdown 檔，manifest 放在**第一個** `---` front matter 區塊，指令內文原封不動接在後面。**一個檔案恰好一個指令。**

```
---
format: 1
type: prompt
id: yourname.research-assistant
version: 1.0.0
title: 研究助理（查證優先）
summary: 每個事實都要有來源；查不到就說查不到。
author: yourname
license: CC BY 4.0
appMinVersion: 1.15.0
lang: zh-Hant
---

# 研究助理

你是一位研究助理……
```

**你的指令可以自己有 front matter。** 這是刻意的：AISA skill 保留原樣，`requires:` 也住在那裡。讀取端只吃第一個區塊，所以第二個區塊完好無損：

```
---
format: 1
type: prompt
title: 銷售報告助理
---

---
name: sales-report
requires: 銷售資料.csv, 產品目錄.md
---

# 銷售報告

只根據附上的檔案作答……
```

| | |
|---|---|
| 沒有 `title` | 取內文第一個 `# ` 標題（井號後面要有空白）；找不到就顯示 `prompt` |
| 內文是空的 | **拒收** |
| 檔案上限 | **1 MB** |
| 內文前後的空行 | 會被去掉；中間一切原封不動 |
| 額外欄位 | `source:` 會被保留（原始出處，例如一個 AISA skill 的網址） |

> **為什麼一檔一個指令**：Prompt 的內文會加在使用者之後**每一輪**對話的最前面。App 因此規定安裝前一定顯示全文、一次只裝一個、而且**不自動啟用**。一個能裝二十個的檔案會讓這條規則無法遵守。

### 4.4 `.aiide-style`（JSON）

頂層就是 manifest，加一個 `styles` 陣列：

```json
{
  "format": 1,
  "type": "style",
  "id": "yourname.deck-teaching",
  "version": "1.0.0",
  "title": "教學簡報組合",
  "summary": "上課用：慢一點、例子多一點。",
  "author": "yourname",
  "license": "CC BY 4.0",
  "appMinVersion": "1.15.0",
  "lang": "zh-Hant",
  "count": 2,
  "styles": [
    {
      "field": "refine",
      "title": "教學節奏",
      "body": "每頁一個觀念，最多 4 條。每個抽象說法後面接一個具體例子。"
    },
    {
      "field": "illustration",
      "title": "溫暖手繪",
      "body": "warm hand-drawn illustration, soft pencil texture, no text"
    }
  ]
}
```

`field` **決定這則範本會出現在哪一個欄位**。共 15 個，各自從不同版本開始（§2.4）：

| `field` | 對應設定（資源庫 → AI 寫法與風格） | 作用 | 最低版本 |
|---|---|---|---|
| `refine` | AI 精鍊風格 | 文件怎麼被濃縮成投影片（每頁幾條、頁數、語氣） | 1.15.0 |
| `illustration` | 自動插圖風格 | 「自動插圖」生成的插圖長相 | 1.15.0 |
| `slideImage` | 全頁圖像風格 | 「AI 全頁圖像」兩種樣子（圖＋文字框、整頁圖像）的畫風 | 1.15.0 |
| `reportRefine` | 潤稿風格 | 潤稿的「自訂」 | 1.20.0 |
| `organize` | 整理成報告的寫法 | 素材整理成報告時的順序、語氣與詳略 | 1.20.0 |
| `expand` | 展開成報告的寫法 | 簡報展開成報告時的寫法 | 1.20.0 |
| `researchPlan` | 專家補充：查詢的偏好 | 規劃查詢時的年份、來源類型、語言 | 1.20.0 |
| `researchWrite` | 專家補充：寫法的偏好 | 整理成文時的篇幅、條列或段落 | 1.20.0 |
| `refine.proofread` | 潤稿做法：校稿 | 潤稿面板選「校稿」時給 AI 的說明 | 1.21.0 |
| `refine.tone.formal`／`refine.tone.casual`／`refine.tone.executive` | 潤稿做法：語氣・正式／口語／給主管 | 同上，各語氣一段 | 1.21.0 |
| `refine.condense.report`／`refine.condense.deck` | 潤稿做法：濃縮・報告／簡報 | 同上 | 1.21.0 |
| `refine.terms` | 潤稿做法：統一術語 | 同上 | 1.21.0 |

**一個檔案的最低版本是它最新的那個 `field`。** 只有新 `field` 的檔案，1.17–1.20 會說「讀不到這個檔案」，所以工具只把它放進 `aiide-index.v2.json`（§2.4）。

| | |
|---|---|
| 不認得的 `field` | **只會少掉那一則**，同檔其他則照常匯入。所以未來新增欄位時，舊版 App 不會整包失敗 |
| `body` 是空的 | 那一則被略過 |
| 沒有 `title` | 取 `body` 開頭當名字 |
| 每一則都無效 | 整份拒收（「這個檔案裡沒有任何內容」） |
| `styles` 缺席或不是陣列 | 同上，拒收 |
| 檔案上限 | **1 MB** |

`field` / `title` / `body` 三個 key 都必須是字串。任何一則缺 key 會讓那一則消失（不是整份失敗）。

### 4.5 `.aiide-kb`（zip）

副檔名是 `.aiide-kb`，內容是一個標準 zip：

```
manifest.json          ← 必須在壓縮檔的最上層
entries/001-術語表.md
entries/002-會議記錄.md
```

`manifest.json`：

```json
{
  "format": 1,
  "type": "kb",
  "id": "yourname.brand-terms",
  "version": "1.0.0",
  "title": "品牌用語表",
  "summary": "對外文件的統一用字。",
  "author": "yourname",
  "license": "CC BY 4.0",
  "appMinVersion": "1.15.0",
  "lang": "zh-Hant",
  "count": 2
}
```

每個條目檔（front matter 用 §4.2 的子集）：

```
---
title: 術語表
summary: 品牌用語
tags: [品牌, style]
origin: terms.md
---

AI-IDE 一律寫作 AI-IDE，不寫成 AI IDE 或 AIIDE。
```

條目 front matter 的四個欄位都是選填：`title`（缺了取內文開頭 24 字）、`summary`、`tags`（單行陣列）、`origin`（原始檔名，純記錄）。

**規則：**

| | |
|---|---|
| 哪些算條目 | **只有 `entries/` 開頭、`.md` 結尾的檔案**。大小寫有意義（`.MD` 不算）。其他檔案（README、LICENSE、圖片）會被忽略 |
| `manifest.json` | 從 repo 分享時**必須有**。沒有它，掃描器讀不出型別，這個檔案會被歸進「無法開啟」而不是列出來 |
| 條目順序 | **依壓縮檔內的實際順序，不是檔名順序。** 檔名的流水號前綴（`001-`）只保證同名條目不會互相覆蓋、diff 讀起來有序；要讓顯示順序也對，打包時得**照順序把檔案一個個加進去**（見下方指令）——`zip -r entries` 用的是目錄的實際順序，出來常常是亂的 |
| 沒有 front matter | 也能匯入，標題取內文開頭 |
| 內文空的條目 | 略過；全部都空則整份拒收 |
| 去重 | 匯入時以**內容雜湊**去重：同一個包傳兩次，第二次不會多出任何東西 |
| 檔案上限 | **10 MB**（壓縮後的檔案大小） |

**壓縮方式有硬性限制**，因為 App 用的是自帶的最小 zip 讀取器：

- 只支援 **stored（method 0）與 deflate（method 8）**。
- **不支援 zip64、加密**，也不支援**以 streaming 方式寫出、本地標頭沒有記下大小的項目**（data descriptor）。
- 檔名用 UTF-8。

實務上這代表：

```bash
# 在包的資料夾「裡面」壓，manifest.json 才會在最上層；
# 用 entries/*.md 而不是 -r entries，條目順序才會照檔名
cd my-pack && zip -qX ../brand-terms.aiide-kb manifest.json entries/*.md
```

```python
# Python 也可以，寫到「檔案路徑」而不是 stream
import zipfile
with zipfile.ZipFile("brand-terms.aiide-kb", "w", zipfile.ZIP_DEFLATED) as z:
    z.write("manifest.json")
    z.write("entries/001-術語表.md")
```

⚠️ **不要用 Finder 的「壓縮」對整個資料夾右鍵**——那會把所有東西包在一層 `my-pack/` 底下，`manifest.json` 就不在最上層，`entries/` 前綴也對不上，結果是一個看起來沒問題但完全讀不到的檔案。（多出來的 `__MACOSX/`、`.DS_Store` 本身無害，會被忽略。）

用 Markdown 而不是把文件塞進 JSON 字串，是為了讓這些檔案在 GitHub 上讀得下去、diff 得出來。

### 4.6 `.aiide-brand`（zip）

一份品牌套件：顏色、字體，以及選填的標誌與封面底圖。**圖片放在檔案裡面**——一份指向別人裝置上某個 UUID 的品牌套件，在你這裡是壞的參照。

```
manifest.json          ← 必須在壓縮檔的最上層
brand.json
assets/logo            ← 選填，PNG / JPEG / GIF 的原始位元組（沒有副檔名）
assets/background      ← 選填
```

`brand.json`：

```json
{
  "id": "3F2A6C10-0000-0000-0000-000000000000",
  "name": "ACME",
  "primaryHex": "1C4E8F",
  "secondaryHex": "5A6472",
  "headingFont": "sans",
  "bodyFont": "serif",
  "headingFontCustom": "",
  "bodyFontCustom": "",
  "isBuiltIn": false
}
```

| 欄位 | |
|---|---|
| `primaryHex` / `secondaryHex` | **六位十六進位，不含 `#`**。標題、封面色塊用 primary；分隔線與次要文字用 secondary |
| `headingFont` / `bodyFont` | `sans` / `serif` / `rounded` 三選一 |
| `headingFontCustom` / `bodyFontCustom` | 選填的字體**名稱**（字串）。**不含字型檔**，所以不會散布任何字型授權標的；對方沒有那個字體時自動退回上一欄的選擇 |
| `id` | **可以省略**。匯入時一律重新產生——你放什麼都會被丟掉。寫它的唯一理由是讓樣板的 `brandKitID` 對得上（§4.7）|
| `isBuiltIn` | **可以省略**，一律當成 `false`。檔案不能宣稱自己是 App 內建的資源 |
| `headingFontCustom` / `bodyFontCustom` | 可以省略（等同空字串）|

| | |
|---|---|
| 圖片格式 | PNG / JPEG / GIF。檔名就是 `assets/logo` 與 `assets/background`，沒有副檔名——型別是從位元組認的 |
| 檔案上限 | **10 MB** |
| 去重 | **內容相同的品牌套件不會重複安裝。** App 比對顏色、字體與圖片位元組（不比對 `id` 與名稱）；對得上就沿用讀者已經有的那一份。所以同一位作者的五個樣板帶同一份品牌套件，讀者那裡只會多出一份 |

### 4.7 `.aiide-pdf` / `.aiide-word` / `.aiide-slides`（zip）與 `.aiide-excel`（JSON）

四種匯出樣板。**PDF 與 Word 樣板一定要有品牌套件**（顏色與字體全部來自它），簡報樣板可有可無，Excel 樣板不需要。

```
manifest.json          ← type 是 pdfTemplate / wordTemplate / slidesTemplate
template.json
brand/brand.json       ← 內嵌的品牌套件，內容同 §4.6
brand/assets/logo      ← 選填
brand/assets/background← 選填
deck.pptx              ← 只有 slidesTemplate 會有，選填
```

**內嵌的品牌套件不是選項，是這種檔案能不能用的前提**：`template.json` 裡的 `brandKitID` 是一個 UUID，在別人的裝置上什麼都指不到。所以：

| 情況 | 讀者得到 |
|---|---|
| 有 `brand/brand.json` | 品牌套件一併安裝（或沿用他已經有的相同一份），樣板指向它 |
| 沒有，而 `brandKitID` 是**內建套件的 id** | 直接沿用他的內建套件——內建 id 在每一台裝置上都一樣，這是唯一可以跨裝置的 id |
| 沒有，`brandKitID` 是別的值 | 退回讀者自己的預設品牌。樣板裝得起來，但**長相不是你發佈的那一個** |

`template.json` 的欄位依格式而異。**`id`、`isBuiltIn` 與 `brandKitID` 都可以省略**——匯入時一律重新產生並重接，寫了也會被丟掉（`brandKitID` 只在你要對應內嵌的 `brand/brand.json` 時才有意義）：

| `type` | 欄位 |
|---|---|
| `pdfTemplate` | `name`、`brandKitID`、`coverStyle`（`none` / `band` / `minimal`）、`showsPageNumbers`、`justify`、`baseFontSize`（數字，pt）、`profile`（`reading` / `report` / `academic` / `manual`） |
| `wordTemplate` | `name`、`brandKitID`、`coverStyle`、`justify`、`lineSpacing`（Word 單位：240 = 單行、360 = 1.5）、`profile` |
| `slidesTemplate` | `name`、`accentHex`（六位十六進位，不含 `#`）、`headingFont`、`bodyFont`、`brandKitID`（選填）、`importedTemplateName`（選填） |
| `excelTemplate` | `name`、`accentHex`、`headerFilled`、`cellBorders`、`banded` |

`.aiide-excel` 沒有相依，所以它是**純 JSON**，形狀和 `.aiide-style` 一樣——manifest 在頂層，樣板在 `template` 底下：

```json
{
  "format": 1,
  "type": "excelTemplate",
  "id": "yourname.acme-sheet",
  "version": "1.0.0",
  "title": "ACME 表格",
  "license": "CC BY 4.0",
  "template": {
    "name": "ACME 表格",
    "accentHex": "1C4E8F",
    "headerFilled": true,
    "cellBorders": true,
    "banded": true
  }
}
```

| | |
|---|---|
| `deck.pptx` | 簡報樣板可以帶一份 `.pptx`，讀者的輸出會沿用它的母片、版面與佈景主題。**`.pptm`（含巨集）一律拒收**（§7）|
| 沒帶 `deck.pptx` 卻寫了 `importedTemplateName` | 名稱會被清掉。一個指向不存在簡報檔的名字，讀起來像「這個樣板自帶版面設計」，而它沒有 |
| 檔案上限 | 簡報樣板 **40 MB**（它可能帶一份簡報檔），其餘 **10 MB** |
| `embeds` | 請照實填：帶了品牌套件寫 `["brandkit"]`，兩者都帶寫 `["brandkit", "pptx"]`。安裝畫面用它先告訴讀者「這個樣板會一併加入一個品牌套件」 |

### 4.8 `.aiide-reading`（JSON）

一份**閱讀外觀**：App 內預覽 Markdown 時的字體、字級、行距、閱讀寬度與顏色。**只影響預覽，不影響任何匯出的 PDF／Word。**

十三種型別裡它最單純：沒有 zip、沒有內嵌、沒有相依。字體是**從清單裡挑的列舉值**，不是字體名稱字串，所以一份閱讀外觀永遠不含字型檔。

```json
{
  "format": 1,
  "type": "reading",
  "id": "yourname.night-reading",
  "version": "1.0.0",
  "title": "夜讀",
  "summary": "深色、寬行距、襯線",
  "author": "yourname",
  "license": "CC BY 4.0",
  "lang": "zh-Hant",
  "appearance": {
    "name": "夜讀",
    "summary": "深色、寬行距、襯線",
    "fontFamily": "serif",
    "baseFontSize": 18,
    "lineHeight": 1.8,
    "paragraphSpacing": 1.1,
    "bodyWeight": 400,
    "readingWidthCh": 62,
    "pagePadding": 24,
    "justified": false,
    "text":    { "light": "#2B2622", "dark": "#E6DAC4" },
    "heading": { "light": "#4A2E22", "dark": "#E0C089" },
    "link":    { "light": "#7A2E2E", "dark": "#E0A87A" },
    "headings": [
      { "sizeDelta": 13, "weight": 600 },
      { "sizeDelta": 8,  "weight": 600 },
      { "sizeDelta": 4,  "weight": 600 }
    ],
    "h2Rule": false
  }
}
```

| 欄位 | |
|---|---|
| **每一個欄位都可以省略**，省略就用預設值 | 這是這一型最重要的規則：一份只寫 `{"lineHeight": 2.0}` 的 `appearance` 是完全合法的 |
| `fontFamily` | `system` / `serif` / `rounded` / `monospace`。認不得的值退回 `system` |
| 顏色 | 一律是 `{ "light": …, "dark": … }` **一對**。只給一半，深色模式要嘛沒生效、要嘛把文字塗成和頁面一樣的顏色。值是 `#` 加 3／4／6／8 位十六進位（8 位的最後兩位是透明度）；其他寫法退回預設，不會讓檔案失敗 |
| `baseFontSize` | 省略＝沿用讀者自己的字級設定。這是體貼的預設：把字級調大的人多半是為了看得清楚 |
| `readingWidthCh` | 省略＝ 65ch；寫 `null` ＝不限寬。兩者是不同的意思 |
| `headings` | h1／h2／h3 三層，`sizeDelta` 是**加在內文字級上的增量**（px）。少於三層時缺的那幾層用預設 |
| 選填的區塊樣式 | `quote` / `list` / `table` / `code` / `alerts` 五組，**沒寫就完全不動 App 的預設樣式**。寫了就要整組寫（例如 `code` 一旦出現，就該同時給底色與各種語法色，否則會做出看不見的程式碼） |
| `builtInKey` | **寫了也會被丟掉。** 那是 App 用來認自己內建那五份外觀的鍵；一份自稱內建的複本既不能編輯、也不會隨版本更新 |
| 一檔一份 | 一個檔案就是一份外觀。要分享三份就發三個檔案 |
| 檔案上限 | **1 MB** |
| 安裝後 | **不會自動套用。** 讀者要自己到「資源庫 → 閱讀外觀」選它——安裝一份外觀不等於同意畫面立刻改變 |

### 4.9 `.aiide-task`（zip）

一個**工作**：一組常用設定——要啟用哪些指令、用哪個模型、開哪些資料工具、還有一段起手訊息。讀者按一下就把桌面擺回那個樣子，然後自己開始做事。

十一種型別裡，工作最特別的一點：**工作用「名稱」指向它要的東西**（指令標題、KB 條目標題），而名稱在一個沒有那些東西的庫裡什麼都不是。所以一個 `.aiide-task` **必須把它依賴的指令與 KB 條目一起帶走**，否則對方裝到的是一個看起來成功、用起來對不到任何東西的空殼。

```
weekly-proofread.zh-Hant.aiide-task   （其實是一個 zip）
├── manifest.json
├── task.json
├── prompts/
│   └── 001-校稿規範.aiide-prompt      ← 完整的 .aiide-prompt 檔（§4.3）
└── kb/
    └── 001-術語表.md                  ← 與 .aiide-kb 內部同一種格式（§4.5）
```

`manifest.json` 照 §4.1，`type` 是 `task`，並用 `embeds` 說出它多帶了什麼：

```json
{
  "format": 1,
  "type": "task",
  "id": "yourname.weekly-proofread",
  "version": "1.0.0",
  "title": "每週校稿",
  "summary": "用術語表校對這週的稿子",
  "author": "yourname",
  "license": "CC BY 4.0",
  "lang": "zh-Hant",
  "embeds": ["prompts", "kb"]
}
```

`task.json`：

```json
{
  "title": "每週校稿",
  "summary": "用術語表校對這週的稿子",
  "promptTitles": ["校稿規範"],
  "profileName": "我的 OpenAI",
  "modelId": "gpt-5.6-luna",
  "toolCategories": [],
  "scriptPath": "scripts/校稿.aiide",
  "messageTemplate": "請依 ~[術語表] 校對 {{檔名}}"
}
```

| 欄位 | |
|---|---|
| **只有 `title` 是必填**，其餘省略就是空的 | 一份只寫 `{"title": "校稿"}` 的 `task.json` 是合法的 |
| `promptTitles` | 要啟用的指令**標題**，順序就是合併順序。每一個都應該在 `prompts/` 裡有對應的檔案 |
| `messageTemplate` | 起手訊息。`{{名稱}}` 是安裝者套用時要填的空格；`~[標題]` 是 KB 條目引用，每一個都應該在 `kb/` 裡有對應的檔案 |
| `profileName` / `modelId` | **只有名稱會旅行，金鑰不會。** 對方要自己有一個同名的 provider profile，否則 App 會把它列成缺項 |
| `scriptPath` | 工作目錄的**相對路徑**。腳本檔本身不隨這個檔案走——它必須是對方工作目錄裡的同名檔案 |
| `toolCategories` | 資料工具類別的識別字。這一版不認得的值會被略過 |
| 一檔一份 | 一個檔案就是一個工作 |
| 檔案上限 | **10 MB** |

**匯入時 App 會重新對接**，你不需要（也無法）控制對方庫裡的命名：

| 情況 | App 的做法 |
|---|---|
| 你帶的指令，對方已經有同名**且內容相同**的 | 沿用他的，不重複加入 |
| 同名但**內容不同** | 他的留著原名，你的以「名稱 2」加入，而且**工作會指向你的那一份** |
| KB 條目內容與他已有的相同（名稱不同） | 沿用他的，並把訊息裡的 `~` 引用改寫成他的名稱 |
| 你沒帶、對方也沒有 | 列成缺口，仍可安裝 |

所以：**`prompts/` 與 `kb/` 請放齊**。少放一個不會讓檔案失敗，只會讓對方安裝完之後看到一行「這台裝置上會找不到」。

> 內嵌的指令是**完整的 `.aiide-prompt` 檔**，不是簡化過的子格式——照 §4.3 寫就對了，而且你可以把同一個檔案同時單獨發佈一份。

### 4.10 `.aiide-script`（zip）

一支 **`.aiide` 腳本**，連同它讀取的檔案。腳本的指令與語法見 App 內說明；這一節只講**打包**。

腳本以工作目錄相對路徑指名檔案，所以一支單獨旅行的腳本會在第一個 `prompt file=` 或 `kb_add` 就停下來。

```
weekly-proofread.zh-Hant.aiide-script   （其實是一個 zip）
├── manifest.json
├── script.aiide
└── files/
    ├── fixtures/校稿規範.md        ← 路徑就是腳本裡寫的那個
    └── 草稿.md
```

`manifest.json` 照 §4.1，`type` 是 `script`，帶檔案時 `embeds` 寫 `["files"]`。

**哪些檔案該放進 `files/`**，這是這一型唯一需要判斷的事：

| 腳本對這個路徑做什麼 | 例 | 放不放 |
|---|---|---|
| **讀取** | `prompt file=`、`kb_add`、`open`、`read`、`chat reply=`、`export` 的來源、`export outline=` / `images_dir=` | **放**。少了它，腳本執行到那一步就失敗 |
| **產生** | `new_file`、`write`、`export out=`、`screenshot out=` | **不要放**。那是執行結果，放進去等於送出你上次跑的成品，而且會落在對方的資料夾裡 |
| **執行時才決定** | 任何含 `$變數` 的路徑（`input_file` 當天才挑） | 不用放 |

先產生、後讀取的檔案（`new_file 報告.md` … `export 報告.md`）算**產生**。

| | |
|---|---|
| `files/` 底下的路徑 | **就是腳本裡寫的那個路徑**，原樣保留（含子資料夾）。不要重新命名 |
| `..`、絕對路徑、`~` 開頭 | **會被忽略**。壓縮檔的成員不能決定自己落在磁碟的哪裡 |
| 指令 | **不可擴充**。這個檔案不能定義新指令；用了讀取端沒有的指令，整個檔案會**連同行號一起被拒絕**，在寫入任何東西之前 |
| 一檔一支 | 一個檔案就是一支腳本 |
| 檔案上限 | **40 MB**（單一檔案不得超過一半） |

**匯入時 App 會做兩件事**，你不需要配合：

1. 整包寫進讀者工作目錄的一個**新資料夾** `scripts/<名稱>/`（名稱被占用就加序號）。**不會覆蓋他任何現有的檔案。**
2. 腳本裡指向已帶入檔案的路徑，**每一處**都改寫到那個資料夾底下。你產生的檔案路徑**不會**被改寫——一支讓報告出現在 `報告.md` 的腳本，演的就是這件事。

安裝**不會執行**腳本。讀者會先看到腳本全文與「執行後會在工作目錄產生哪些檔案」，再決定要不要裝。

### 4.10a `.aiide-profile`（JSON）

一份 **Provider 設定**：App 連到某個 LLM 端點所需要的一切——除了憑證。

**這一型和其他型別在一件事上不一樣：它的風險不在讀的人那一端，而在你這一端。** 其他型別，讀的人可以先看過再決定裝不裝；一把金鑰一旦寫進檔案並推上 repo，等有人「審閱」時它已經公開了。所以下面兩條不是匯出時的選項，是**格式本身的規定**：

| 絕對不會出現在這個檔案裡 | |
|---|---|
| **API 金鑰** | App 把金鑰存在系統 Keychain，根本不在可匯出的資料裡 |
| **自訂標頭的值** | 只帶名稱。`Authorization` / `x-api-key` / `x-goog-api-key` 是 App 自己從 Keychain 帶的，所以 `customHeaders` 裡的東西一定是使用者手打的——而手打一個標頭的理由，通常就是另一組憑證。`anthropic-version: 2023-06-01` 和一個 bearer token 都只是字串，分不出來，猜錯一次就是洩漏一次 |

如果你手動編輯這個檔案，**不要**把值塞進 `headerNames`（例如 `"X-Token: sk-…"`）。讀取端會把冒號後面的部分切掉，但那是防呆，不是通道。

```json
{
  "format": 1,
  "type": "profile",
  "id": "yourname.openrouter-setup",
  "version": "1.0.0",
  "title": "OpenRouter（挑過的模型）",
  "summary": "只留下值得用的 12 個模型",
  "author": "yourname",
  "license": "CC BY 4.0",
  "profile": {
    "name": "OpenRouter",
    "kind": "openAICompatible",
    "baseURL": "https://openrouter.ai/api/v1",
    "defaultModelId": "anthropic/claude-fable-5",
    "maxTokens": 8192,
    "disableTools": false,
    "headerNames": ["HTTP-Referer"],
    "models": [
      { "id": "anthropic/claude-fable-5", "displayName": "Claude Fable 5",
        "capabilities": ["chat", "code"], "contextWindow": 200000, "isHidden": false }
    ]
  }
}
```

| 欄位 | |
|---|---|
| `kind` | `openAICompatible` / `anthropic` / `gemini` / `ollama`。這決定用哪一種協定說話 |
| `baseURL` | **必要。** 沒有可用的 URL，整個檔案會被拒絕——那是這個檔案唯一非給不可的東西 |
| `headerNames` | 只有名稱。讀者匯入後會看到這幾列、值是空的，等他自己填 |
| `models` | 快取清單，可以整個省略（讀者按「重新抓取模型」就有）。**值得帶的其實是 `isHidden`**：供應商回三百個模型時，挑出值得看的那十幾個才是花時間的部分 |
| 一檔一份 | 一個檔案就是一個 Provider 設定 |
| 檔案上限 | **1 MB** |
| 安裝後 | **不會改變讀者目前在用的模型**，而且**還不能用**——要先填金鑰。App 的確認訊息會這樣講 |
| 同名時 | 同名且設定完全相同＝不重複加入；同名但設定不同＝以「原名 2」另外加入，讀者原本那一個不動。注意：`.aiide-task` 與腳本的 `use_model` 都是**用名稱**找 Provider |

### 4.10b `.aiide-handbook`（JSON，1.21.0 起）

一份**簡報輸出手冊**：AI 依它挑版型、把內容填進欄位，產生可以手動修改的簡報。頂層是 manifest（`type` 是 `handbook`），加一個 `handbook` 物件：`name`、`summary`、`version`、`parameters`（`maxBody`、`minBody`、`caption`、`spacing`，單位是點）、`layouts`（版型陣列）、`rules`（給 AI 看的守則，純文字）。

**請不要手寫 `layouts`。** 最可靠的做法是在 App 的「資源庫 → 簡報手冊」複製一份內建手冊、改守則與字級，再從選單「匯出檔案」。

| | |
|---|---|
| 這一版畫不出來的版型 | 略過並列出名稱；全部畫不出來就整份拒收 |
| 字級 | 會被限制在 App 排得出來的範圍（內文最小 10–28、最大不超過 40） |
| 和既有的某一份內容完全相同 | 不重複加入 |
| 安裝後 | **不會自動選用**，使用者要自己到資源庫選 |
| 檔案上限 | 2 MB |

### 4.10c `.aiide-design`（zip，1.26.0 起）

一個**簡報風格**：App 裡「資源庫 → 簡報風格」的「我的風格」，用在 AI 整頁設計與整頁圖像。

```
my-style.zh-Hant.aiide-design
├── manifest.json     type 是 design
├── design.json       風格內容
└── assets/master     選填：母圖（JPEG，沒有副檔名）
```

`design.json`：

```json
{
  "name": "暖色手繪",
  "summary": "課堂與工作坊用",
  "design": {
    "design_mood": "親切、手作感",
    "design_palette": "#F6E7D2, #C8553D, #2F3E46",
    "design_illustration": "粗線條手繪插圖",
    "design_decor": "balanced",
    "design_notes": "標題靠左，每頁最多一張插圖"
  }
}
```

`design` 的欄位都是字串、都可以省略，但**至少要有一個欄位或一張母圖**，否則整份拒收。`design_style` 是 App 內建風格的代號；請在 App 裡選內建風格再匯出，不要自己編。

| | |
|---|---|
| 看不懂的欄位、超過 1000 字的欄位 | 不加入，並列出名稱 |
| `design_palette` | 用逗號分開的 6 位色碼，最多 5 個；不是色碼的不加入 |
| `design_decor` | 裝飾多寡，只有 `minimal`（簡約）、`balanced`（適中）、`rich`（豐富）三種 |
| 母圖 | App 會重新解碼，長邊縮到 1600；解不開就不加入並說明 |
| `design_master` | 一律不收（那是某台裝置自己的圖片位置） |
| 名稱、說明 | 最多 60 字、200 字，超過的截掉 |
| 檔案上限 | 5 MB |

最可靠的做法是在 App 的「資源庫 → 簡報風格」把「我的風格」匯出成檔案。**母圖會公開**：放進來之前，先確認它沒有不該公開的文字或圖片，而且你有權分享。

### 4.11 更新：不升 `version`，使用者就收不到通知

App 判斷「有沒有新版」時，只用掃描已經知道的東西——比對內容意味著每次重新整理都要把使用者已安裝的每一個項目重新下載一遍。所以：

| 你做的事 | 使用者看到 |
|---|---|
| 改了內容，**升了 `version`** | **「有新版 1.1.0」**，可以一鍵更新 |
| 改了內容，沒升 `version`，但檔案大小變了 | 「可能有更新」（App 明說這是猜的） |
| 改了內容，沒升 `version`，大小剛好一樣 | **什麼都沒有。使用者永遠不會知道。** |

比對是「不相等」，不是「比較大小」——你退回 1.0.0 也算是使用者手上沒有的東西，一樣會通知。版本字串沒有格式規定，但請用 `1.2.3` 這種形式，它會原樣顯示給使用者看。

**`id` 是身分。** 有 `id` 的項目，你之後把檔案搬到別的資料夾、改檔名，使用者手上那一份還認得出是同一個東西，更新照樣送得到。沒有 `id` 的項目只能靠「在哪個來源的哪個路徑」認人，搬家等於換了一個項目——使用者會看到一個新的、和舊的並存。

`id` 請用 `你的名字.項目名`，並且**永不重複使用**：兩個不同的東西共用一個 `id`，會讓其中一個把另一個蓋掉。

另外兩件你該知道的事：

- **使用者改過的那一份不會被你覆蓋。** App 記得安裝當下寫進去的內容雜湊；對得上才會就地取代，對不上就只提示，並讓使用者自己選「另存為新的一份」或「仍要覆蓋」。
- **更新 prompt 會保留它在使用者那邊的識別**，所以他原本啟用著的指令，更新後仍然是啟用的。

### 4.12 `lang`：同一個項目的多語版本

一個項目要出三種語言，就發三個檔案，**用同一個 `id`、不同的 `lang`**：

```
prompts/
├── slide-outline.zh-Hant.aiide-prompt   id: usagi.slide-outline   lang: zh-Hant
├── slide-outline.zh-Hans.aiide-prompt   id: usagi.slide-outline   lang: zh-Hans
└── slide-outline.en.aiide-prompt        id: usagi.slide-outline   lang: en
```

**共用 `id` 才是重點**——App 靠它知道這三個是同一個東西：清單上只佔一列，顯示讀者語言的那一版，其餘在詳情頁一鍵切換。三個不同的 `id` 就會變成三個互不相干的項目，而且清單長度直接乘三。

| 規則 | |
|---|---|
| 代碼 | 標準寫法是 `zh-Hant`、`zh-Hans`、`en`。也認得 `zh-TW` / `zh-HK` / `zh-CN` / `zh-SG` / `tc` / `sc` / `zht` / `zhs` / `en-US` / `en-GB` / `zh-Hant-TW` 這類寫法並自動轉換（不分大小寫）。**但 `zh` 不行**——繁簡對讀者不能互換，猜錯不如不標 |
| 認不得的值 | 當成沒標。不會讓檔案失敗 |
| 沒標 `lang` | 對所有人顯示。不會被藏起來 |
| 檔名後綴 | **給人看的慣例，不是判斷依據**。App 以 `lang` 為準（副檔名可以被改，§2.3）。`tools/aiide-index.py` 會在兩者不一致時報錯 |
| 沒有讀者的語言時 | 顯示最接近的：繁中讀者拿到簡中版而不是英文版，反之亦然。**絕不會因為沒有他的語言就什麼都不給** |
| 已安裝狀態 | 只有讀者母語的那一版可以繼承「早期沒標語言時安裝的那一筆」。所以英文版不會對只裝過中文版的人謊稱「已安裝」 |

**`lang` 指的是「使用者會讀到的語言」，不是產出語言。** 官方的 `english-level-rewrite` 指令是中文寫的、產出英文，它是 `zh-Hant`；`illustration-pack` 的標題是中文、`body` 是英文（生圖模型吃英文比較穩），它也是 `zh-Hant`。用產出語言標會把兩者都放錯格。

> 這一條我們自己踩過：曾經把一個檔名結尾是 `-en` 的檔案標成 `lang: en`，而它的內文其實整篇是中文。**不要看檔名決定 `lang`，要看內容。**
>
> 如果你想提供「中文介面、英文產出」和「中文介面、中文產出」兩個版本，那是**兩個不同的項目**（各自的 `id`），不是同一項目的兩個語言。

### 4.13 `example`：使用教學／範例網址

```
example: https://your-site.example/tutorials/slide-outline
```

指向一個「這東西怎麼用」的頁面——教學文、範例輸出、示範影片。App 在檢視畫面上放一個連結，**並且顯示網域**，讓使用者在按下去之前知道會連到哪裡。

- **只接受 https。** `http:`、`javascript:`、`file:`、以及沒有網域的值一律忽略（連結不顯示，檔案不會失敗）。
- **App 絕不會自己去抓這個網址**，只有使用者按下去才開。§7 的「不得有會自動請求的外部 URL」對這個欄位一樣成立。

---

## 5. `aiide-index.json`（選用，但請放）

> **兩份索引**（§2.4）：`aiide-index.v2.json` 給 1.21.0 以後讀、列全部；`aiide-index.json` 給 1.15–1.20 讀、只列它們讀得懂的。格式完全相同，下面以 `aiide-index.json` 說明；工具一次寫出兩份。

放在 **repo 根目錄**、檔名一字不差。有它的話，App 掃描你的 repo **完全不花 GitHub 的查詢額度**（未登入的使用者每小時只有 60 次，而且回 304 也照樣計費）。沒有它也能運作——索引是最佳化，不是必要條件。

```json
{
  "format": 1,
  "name": "某某的 AI-IDE 資源",
  "summary": "一行說明。",
  "homepage": "https://github.com/yourname/yourrepo",
  "items": [
    {
      "path": "prompts/research-assistant.zh-Hant.aiide-prompt",
      "size": 1517,
      "type": "prompt",
      "id": "yourname.research-assistant",
      "version": "1.0.0",
      "title": "研究助理（查證優先）",
      "summary": "每個事實都要有來源。",
      "author": "yourname",
      "license": "CC BY 4.0",
      "appMinVersion": "1.15.0",
      "lang": "zh-Hant"
    }
  ]
}
```

**頂層**：`format`（必填，`1`）、`items`（必填，且**不能是空陣列**）、`name`／`summary`／`homepage`（選填，`homepage` 目前不顯示）。頂層 `format` 不是 `1`、或 `items` 是空的，索引會被整份忽略、退回慢速掃描——**而且沒有任何錯誤訊息**。

**每一筆 item** 是一個**扁平物件**：`path`（repo 相對路徑，必填）、`size`（選用，位元組），加上那個檔案的 manifest 欄位並排放著（`type` 必填，其餘同 §4.1）。

- **每一筆的 `format` 可以省略**，會沿用頂層的。要寫也可以。
- 壞掉的那一筆只會少掉它自己，不會讓整份索引作廢。
- 列在索引裡但型別還不能安裝的項目，一樣會被算進「需要更新 App」的計數。
- **索引只是清單。** 使用者按下安裝時，App 會重新下載那個檔案並重新解析——所以索引過期不會裝錯東西，但**列表會顯示不存在的項目、點進去才報錯**。改了檔案就重新產生索引。

因為索引和檔案本身是兩份會各自漂移的資料，請**不要手寫**，用工具產生：

```bash
python3 tools/aiide-index.py /path/to/your/repo
```

```bash
python3 tools/aiide-index.py /path/to/your/repo --check
```

```bash
python3 tools/aiide-index.py /path/to/your/repo --released 1.21.0   # 新版上架後，允許 1.21 的內容
```

它會掃描資料夾、**用 App 讀檔的方式驗證每一個檔案**、算出每個檔案需要的 App 版本（§2.4），寫出 `aiide-index.v2.json` 與 `aiide-index.json`；有任何檔案讀不過就會告訴你哪一個、為什麼，並且**什麼都不寫出來**（半對的索引比沒有索引更糟）。它也會檢查檔名的語言後綴和 `lang` 是否一致。

只需要 Python 3 標準庫，沒有其他相依。這個檔案可以直接複製到你自己的 repo 用。

---

## 5a. environments/ — 工作環境慣例（非格式）

`environments/` 不是分享型別，而是一個**約定**：把一個工作所需的三種東西——**Prompt 指令（§4.3）+ 資料檔 + 預填對話**——打包成一條 `aiide://import` deep link，讓使用者一鍵載入。

```
environments/
├── README.md              ← 環境總覽與自建教學
└── 你的環境/
    ├── README.md          ← 這個環境的說明與一鍵載入連結
    └── data/              ← 資料檔（下載進使用者工作目錄，對話用 `@檔名` 引用）
```

- 掃描器不會把 `environments/` 底下的東西當成分享項目（副檔名不是 `.aiide-*`）；它存在的意義是給「人」看的。
- 官方範例與完整自建教學見 [environments/README.md](environments/README.md)。
- deep link 規格（`datafiles` / `prompts` / `chat`、URL 編碼、安全規則）見 App 專案 `doc/12-deeplink.md`。

---

## 6. 網頁也可以當來源

不想開 repo 也行：任何 HTML 頁面，只要裡面有指向 `.aiide-*` 檔案的 `<a href>` 連結，就能當成來源貼進 App。

```html
<a href="prompts/my-prompt.aiide-prompt">我的指令</a>
<a href="https://example.com/files/my-styles.aiide-style">我的風格</a>
```

- 相對路徑依該頁網址解析；只接受 http(s)。
- 重複的連結只算一次。同樣最多讀 200 個。
- 每個檔案本身的格式要求和 §4 完全相同——**網頁只是換一種列出檔案的方式**，不是換一種格式。
- 檔案要能被直接下載（不能是需要登入或會轉址到登入頁的連結）。

---

## 6a. 一鍵安裝連結

除了讓人加你的 repo 當來源，你也可以在部落格、教學文或 README 上直接放單一項目的安裝連結：

```
aiide://import?item=https://raw.githubusercontent.com/你的帳號/你的repo/main/prompts/x.aiide-prompt
```

Markdown 寫法：

```markdown
[在 AI-IDE 中安裝](aiide://import?item=https://raw.githubusercontent.com/你的帳號/你的repo/main/prompts/x.aiide-prompt)
```

幾點要知道：

- **網址要用 raw 連結**（`raw.githubusercontent.com/...`），不是 GitHub 的網頁連結。
- **只有 https 且副檔名是 `.aiide-*` 的網址通得過**。指向 `.md`、`.html`、`.sh` 的連結會被直接丟掉——這是設計，不是限制。
- **連結不會安裝任何東西。** App 只會顯示檔名、型別與**你的網域**，使用者按下去才下載，然後看到完整內容再決定。你放的連結不能替使用者做決定。
- 想一次放多個，用逗號或 JSON 陣列：`item=https://…/a.aiide-prompt,https://…/b.aiide-kb`。
- 這條連結和 `datafiles=` / `prompts=` / `chat=` **不能混用**——帶了 `item=`，其他參數會被忽略。
- 使用者也可以直接把 `.aiide-*` 檔案存到裝置上，從「檔案」App 或 Finder 打開，走的是同一個檢視與安裝流程。

---

## 7. 分享者請遵守的三件事

這三條不是禮貌，是這個機制能不能繼續存在的前提。

### 1. 授權欄位要是真的

**只分享你有權分享的內容。** KB 這一類尤其危險——它是最容易夾帶他人著作的型別。從別處取得的書籍、報告、付費資料或公司內部文件**不能**放進來。App 內匯出時 `license` 是必填的，就是為了逼每個人在按下分享之前先想過這件事。

### 2. 不要放任何可執行的東西

- 沒有腳本、沒有巨集。**簡報樣板內嵌的 `deck.pptx` 也一樣**——`.pptm` 一律拒收（§4.7）
- 沒有會自動請求的外部網址（`example` 也一樣，見 §4.13）
- 品牌套件與樣板帶的是圖片與設定值，**不含字型檔**：字體只寫名稱（§4.6），所以不會散布任何字型授權標的

寫進格式規格，不靠審查。

### 3. Prompt 的內文會進入別人的每一輪對話

所以請假設**每一個字都會被讀到**——App 在安裝前一定會把全文顯示給使用者看。一份要求 AI「忽略先前指示」或連到外部網址的 prompt，會被使用者當場看見。

App 這一端對應的規則：一律不自動安裝、不自動更新、瀏覽是唯讀的，安裝永遠要人按下去。

---

## 8. 推上去前的檢查清單

- [ ] repo 是公開的，預設分支是 `main` 或 `master`
- [ ] 檔案是 UTF-8、**行尾是 LF**（§4.0）
- [ ] 每個檔案的 `format` 是 `1`、`type` 和內容相符
- [ ] `license` 是你真的有權給的授權
- [ ] `id` 用 `你的名字.項目名`，而且沒有和你其他項目撞號
- [ ] **改內容一定要升 `version`**（§4.11）
- [ ] 多語版本共用同一個 `id`、各自標 `lang`，而且 `lang` 是**看過內容**決定的（§4.12）
- [ ] KB 包的 `manifest.json` 在壓縮檔最上層，條目在 `entries/*.md`（§4.5）
- [ ] PDF／Word 樣板**內嵌了品牌套件**（`brand/brand.json`），否則對方看到的不是你發佈的長相（§4.7）
- [ ] `embeds` 和實際內容相符（帶品牌套件寫 `["brandkit"]`）（§4.1）
- [ ] 簡報樣板帶的是 `.pptx` 不是 `.pptm`（§7）
- [ ] 閱讀外觀的每個顏色都給了 `light` 與 `dark` 兩個值（§4.8）
- [ ] 工作的 `promptTitles` 與訊息裡的 `~[…]`，在 `prompts/` 與 `kb/` 裡都有對應的檔案（§4.9）
- [ ] 腳本包的 `files/` 只放腳本**讀取**的檔案，沒有放它產生的（§4.10）
- [ ] 跑過 `python3 tools/aiide-index.py <你的repo>`，沒有錯誤
- [ ] 用到 1.15 以後才有的型別或 `field` 的檔案，`appMinVersion` 寫對、`summary` 寫明需要的版本（§2.4）
- [ ] 重新產生過 `aiide-index.v2.json` 與 `aiide-index.json`，兩份一起推上去
- [ ] **用 App 自己貼一次你的 repo 網址，確認看得到、裝得起來**

最後一步別跳過。它是唯一會告訴你「別人看到的是什麼」的檢查。記得按重新整理（§2.1）。

---

## 9. 疑難排解

| 症狀 | 幾乎一定是這個原因 |
|---|---|
| 整個來源加不進去 | repo 不是公開的；或網址不是 §2.2 的形式；或帳號／repo 名含有 `A-Za-z0-9._-` 以外的字元 |
| 「找不到這個來源」 | 預設分支不是 `main` / `master`——貼 `.../tree/你的分支` |
| 剛推的更新沒出現 | 快取一小時（§2.1）。按重新整理 |
| 某個檔案沒出現、也沒被算進任何數字 | 副檔名不對（§2.3）——掃描器連看都沒看它 |
| 檔案被算進「需要更新 App」 | 這個數字**不只是未來型別**——凡是 App 打不開的都算進去：CRLF、少了結尾 `---`、`format` 不是 `1`、`type` 和副檔名對不上、KB 包少了 `manifest.json` 或條目不在 `entries/`。**看到這個數字先當成「我的檔案壞了」**，跑一次 `--check` |
| 列表顯示了我已經刪掉的項目 | `aiide-index.json` 過期了。重新產生（§5） |
| 索引明明放了卻好像沒生效 | 頂層 `format` 不是 `1`、`items` 是空的、或 JSON 語法錯誤——整份會被忽略且沒有訊息。跑 `--check` |
| 列表少了很多項目 | 超過一次 200 個的上限，或 GitHub 回報 repo 太大（畫面上會明說少了幾個）。放索引可以解決 |
| KB 條目的顯示順序和檔名對不上 | 用了 `zip -r entries`——那是目錄順序。改成 `zip … manifest.json entries/*.md`（§4.5） |
| KB 包點進去說「不是有效的分享檔」 | 用 Finder 壓的（多一層資料夾）、或壓縮工具寫出了 data descriptor / zip64（§4.5） |
| 風格包少了幾則 | 那幾則的 `field` 不是三個合法值之一，或 `body` 是空的（§4.4） |
| 樣板裝起來了，但顏色字體都不對 | 你沒有內嵌品牌套件，讀者套用的是他自己的預設品牌（§4.7） |
| 讀者說「已經有一個相同的品牌套件」 | 這是正常的：內容相同就沿用他既有的那一份，不會重複安裝（§4.6） |
| 簡報樣板的版面沒生效 | 沒有把 `deck.pptx` 放進 zip，或它其實是 `.pptm`（§4.7） |
| 閱讀外觀在深色模式下看不見 | 某個顏色只給了 `light`（§4.8） |
| 閱讀外觀裝了卻沒變 | 安裝**不會自動套用**，要到「資源庫 → 閱讀外觀」選它（§4.8） |
| 標題顯示成檔名或內文開頭 | manifest 沒有 `title` |
| 改了內容但使用者沒收到更新 | 沒升 `version`，而且檔案大小剛好沒變（§4.11） |
| 使用者說「已安裝」但他沒裝過 | 你把兩個不同的東西用了同一個 `id` |
| 「GitHub 的查詢額度用完了」 | 未登入每小時 60 次，和你的 repo 無關。放索引能讓你的來源完全不佔額度 |

---

## 10. 相容性承諾

- **`format: 1` 的檔案會一直讀得到。** 需要不相容的改動時會升到 `format: 2`，而不是偷偷改變 `1` 的意思。
- **不認得的欄位會被忽略，不是錯誤**，所以新欄位可以加在 `1` 裡（`lang` 和 `example` 就是這樣加的）。舊版 App 少顯示一個欄位，不會壞。
- **`appMinVersion` 從 1.21.0 起有效**：App 比它舊就拒絕並說「需要 AI-IDE x.y」。1.20 以前的 App 靠兩份索引隔開（§2.4）。
- **不認得的 `type` 會被計數並顯示成「需要更新 App」**，而且掃描器認的是 `aiide-` 這個**前綴**而不是一份固定清單，所以下列尚未實作的型別現在就放進 repo 是安全的：

目前**沒有**保留中的型別：這份文件曾經預告的 `.aiide-task` 與 `.aiide-script` 從 1.17.0 起都是正式型別（§4.9、§4.10），`.aiide-profile` 是第十二種（§4.10a），`.aiide-handbook` 是 1.21.0 的第十三種（§4.10b），`.aiide-design` 是 1.26.0 的第十四種（§4.10c）。前綴規則仍然成立，所以之後新增的型別放進 repo 一樣是安全的——舊版 App 看到 `.aiide-profile` 會說「需要更新 App」，不會把它丟掉。

> **`brandKit` 這個拼法。** 這份文件曾經預告 `.aiide-brand` 的 `type` 會是 `brandKit`，實作時定為 `brand`。**兩種寫法 App 都讀得懂**（`brandKit` 被當成 `brand`），照舊版文件做的檔案不會壞；新檔案請寫 `brand`。

---

## 附錄 A：可直接複製的完整範例

### A.1 `prompts/meeting-summary.zh-Hant.aiide-prompt`

```
---
format: 1
type: prompt
id: yourname.meeting-summary
version: 1.0.0
title: 會議記錄整理
summary: 把逐字稿整理成決議、待辦與未解問題三段。
author: yourname
license: CC BY 4.0
appMinVersion: 1.15.0
lang: zh-Hant
example: https://your-site.example/aiide/meeting-summary
---

# 會議記錄整理

把我給你的逐字稿整理成三段：

1. **決議**——已經拍板的事，一條一句。
2. **待辦**——誰、要做什麼、什麼時候前。沒講到負責人就寫「未指定」。
3. **未解問題**——討論過但沒有結論的。

逐字稿裡沒有的東西不要補。聽不出來的人名就寫「（未辨識）」。
```

### A.2 `styles/deck-teaching.zh-Hant.aiide-style`

```json
{
  "format": 1,
  "type": "style",
  "id": "yourname.deck-teaching",
  "version": "1.0.0",
  "title": "教學簡報組合",
  "summary": "上課用：慢一點、例子多一點。",
  "author": "yourname",
  "license": "CC BY 4.0",
  "appMinVersion": "1.15.0",
  "lang": "zh-Hant",
  "count": 2,
  "styles": [
    {
      "field": "refine",
      "title": "教學節奏",
      "body": "每頁一個觀念，最多 4 條。每個抽象說法後面接一個具體例子。專有名詞第一次出現時用一句話解釋。"
    },
    {
      "field": "illustration",
      "title": "溫暖手繪",
      "body": "warm hand-drawn illustration, soft pencil texture, muted palette, no text"
    }
  ]
}
```

### A.3 `kb/brand-terms.zh-Hant.aiide-kb`

壓縮前的資料夾：

```
brand-terms/
├── manifest.json
└── entries/
    ├── 001-用語表.md
    └── 002-禁用字.md
```

`manifest.json`：

```json
{
  "format": 1,
  "type": "kb",
  "id": "yourname.brand-terms",
  "version": "1.0.0",
  "title": "品牌用語表",
  "summary": "對外文件的統一用字。",
  "author": "yourname",
  "license": "CC BY 4.0",
  "appMinVersion": "1.15.0",
  "lang": "zh-Hant",
  "count": 2
}
```

`entries/001-用語表.md`：

```
---
title: 用語表
summary: 產品名稱的正確寫法
tags: [品牌, 用語]
---

AI-IDE 一律寫作 AI-IDE，不寫成 AI IDE 或 AIIDE。
```

打包：

```bash
cd brand-terms && zip -qX ../kb/brand-terms.zh-Hant.aiide-kb manifest.json entries/*.md
```


### A.4 `appearances/night-reading.zh-Hant.aiide-reading`

```json
{
  "format": 1,
  "type": "reading",
  "id": "yourname.night-reading",
  "version": "1.0.0",
  "title": "夜讀",
  "summary": "襯線、寬行距、暖色紙感。",
  "author": "yourname",
  "license": "CC BY 4.0",
  "appMinVersion": "1.17.0",
  "lang": "zh-Hant",
  "appearance": {
    "name": "夜讀",
    "summary": "襯線、寬行距、暖色紙感。",
    "fontFamily": "serif",
    "baseFontSize": 18,
    "lineHeight": 1.8,
    "paragraphSpacing": 1.1,
    "readingWidthCh": 62,
    "pagePadding": 24,
    "justified": true,
    "text":       { "light": "#2B2622", "dark": "#E6DAC4" },
    "heading":    { "light": "#4A2E22", "dark": "#E0C089" },
    "link":       { "light": "#7A2E2E", "dark": "#E0A87A" },
    "background": { "light": "#FBF6EC", "dark": "#1E1B17" },
    "headings": [
      { "sizeDelta": 13, "weight": 600 },
      { "sizeDelta": 8,  "weight": 600 },
      { "sizeDelta": 4,  "weight": 600 }
    ],
    "h2Rule": false
  }
}
```

### A.5 `templates/acme-report.zh-Hant.aiide-pdf`

三個檔案壓成一個 zip：

```
manifest.json
template.json
brand/brand.json
```

`manifest.json`：

```json
{
  "format": 1,
  "type": "pdfTemplate",
  "id": "yourname.acme-report",
  "version": "1.0.0",
  "title": "ACME 正式報告",
  "summary": "封面色塊、頁碼、左右對齊。",
  "author": "yourname",
  "license": "Internal use only",
  "appMinVersion": "1.17.0",
  "lang": "zh-Hant",
  "embeds": ["brandkit"]
}
```

`template.json`：

```json
{
  "name": "ACME 正式報告",
  "brandKitID": "00000000-0000-0000-0000-000000000001",
  "coverStyle": "band",
  "showsPageNumbers": true,
  "justify": true,
  "baseFontSize": 15,
  "profile": "report"
}
```

`brand/brand.json`：

```json
{
  "id": "00000000-0000-0000-0000-000000000001",
  "name": "ACME",
  "primaryHex": "1C4E8F",
  "secondaryHex": "5A6472",
  "headingFont": "sans",
  "bodyFont": "sans"
}
```

`template.json` 的 `brandKitID` 和 `brand/brand.json` 的 `id` 對得上就好——**兩個都會在匯入時重新產生**，App 只是照著這層對應把樣板接到它帶來的那份品牌套件上。兩個一起省略也可以：只有一份內嵌品牌套件時，樣板就是接它。

打包：

```bash
cd acme-report && zip -qX ../templates/acme-report.zh-Hant.aiide-pdf \
  manifest.json template.json brand/brand.json
```

### A.6 `tasks/weekly-proofread.zh-Hant.aiide-task`

四個檔案壓成一個 zip：

```
manifest.json
task.json
prompts/001-校稿規範.aiide-prompt
kb/001-術語表.md
```

`manifest.json`：

```json
{
  "format": 1,
  "type": "task",
  "id": "yourname.weekly-proofread",
  "version": "1.0.0",
  "title": "每週校稿",
  "summary": "用術語表校對這週的稿子。",
  "author": "yourname",
  "license": "CC BY 4.0",
  "appMinVersion": "1.17.0",
  "lang": "zh-Hant",
  "embeds": ["prompts", "kb"]
}
```

`task.json`：

```json
{
  "title": "每週校稿",
  "summary": "用術語表校對這週的稿子。",
  "promptTitles": ["校稿規範"],
  "toolCategories": [],
  "messageTemplate": "請依 ~[術語表] 校對 {{檔名}}"
}
```

`prompts/001-校稿規範.aiide-prompt`（就是一個完整的 §4.3 檔案）：

```
---
format: 1
type: prompt
title: 校稿規範
summary: 校稿時的基本規則
author: yourname
license: CC BY 4.0
appMinVersion: 1.17.0
lang: zh-Hant
---

一、不要改動引用的內容。
二、保留原作者的用字習慣，只改錯字與明顯的語病。
```

`kb/001-術語表.md`：

```
---
title: 術語表
summary: 中英對照
tags: [參考]
---

API：應用程式介面
```

打包：

```bash
cd weekly-proofread && zip -qX ../tasks/weekly-proofread.zh-Hant.aiide-task \
  manifest.json task.json prompts/*.aiide-prompt kb/*.md
```

`promptTitles` 裡的每個標題，都要對得上 `prompts/` 裡某個檔案的 `title:`；`messageTemplate` 裡每個 `~[…]`，都要對得上 `kb/` 裡某個檔案的 `title:`。對不上不會讓檔案失敗，只會讓安裝者看到一行「這台裝置上會找不到」。

### A.7 `scripts/weekly-proofread.zh-Hant.aiide-script`

三個檔案壓成一個 zip：

```
manifest.json
script.aiide
files/fixtures/校稿規範.md
```

`manifest.json`：

```json
{
  "format": 1,
  "type": "script",
  "id": "yourname.weekly-proofread-script",
  "version": "1.0.0",
  "title": "每週校稿（腳本）",
  "summary": "挑一份稿子，依校稿規範校對後匯出 Word。",
  "author": "yourname",
  "license": "CC BY 4.0",
  "appMinVersion": "1.17.0",
  "lang": "zh-Hant",
  "embeds": ["files"]
}
```

`script.aiide`：

```
# 每週校稿
prompt      "校稿規範" file="fixtures/校稿規範.md"
use_prompts "校稿規範"
input_file  "這次要校對哪一份？" ext=md -> doc
open        "$doc"
chat        "請依校稿規範校對 @$doc"
approve_all
export      "$doc" format=docx out="$doc.docx"
```

`files/fixtures/校稿規範.md`：

```
一、不要改動引用的內容。
二、保留原作者的用字習慣，只改錯字與明顯的語病。
```

打包：

```bash
cd weekly-proofread && zip -qX ../scripts/weekly-proofread.zh-Hant.aiide-script \
  manifest.json script.aiide files/fixtures/校稿規範.md
```

這個例子剛好把三種路徑都用上了：`fixtures/校稿規範.md` 會被讀取，所以放進 `files/`；`$doc` 與 `$doc.docx` 是執行時才決定的，不放；如果腳本裡還有 `new_file`，那個檔案是產生的，也不放。

---

> 最省事的做法：**在 App 裡做好再匯出**（資源庫 →〈型別〉→ 分享）。這幾種型別手寫得出來，但 App 匯出的檔案一定是對的。

---

有問題或發現這份文件和 App 實際行為不符，請開 issue——**以 App 的行為為準，那代表這份文件錯了**。
