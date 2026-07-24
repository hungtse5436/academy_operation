# Notion 資料表與欄位規則

## 固定主要資料表

「學院成員」總表是新成員資料的主要 source of truth：

- Database URL：`https://app.notion.com/p/statementdog-academy/25d2dbe8aa6f4d21af529348e4906ab0`
- Database ID：`25d2dbe8aa6f4d21af529348e4906ab0`
- 已知 view URL：`https://app.notion.com/p/statementdog-academy/25d2dbe8aa6f4d21af529348e4906ab0?v=647dabc5ee994524ac0de150eecd7f17`

每次操作都以 Database URL 或 ID 重新 fetch schema。不得假設 data source ID、view ID、欄位或選項仍與歷史快照相同。

## 總表欄位語意

依目前 schema，優先使用下列語意對應；仍須以即時 schema 為準：

| 資料語意 | 常見欄位 |
|---|---|
| 姓名 | `Name` |
| Google 帳號 | `Email` |
| Google 名字 | `Google 名字` |
| Notion 帳號 | `Notion 帳號` |
| 財報狗帳號 | `財報狗帳號` |
| Discord ID | `Discord ID` |
| Discord 數字 ID | `Discord code` |
| 研究員系級 | `系級` |
| 顧問公司與職稱 | `工作／實習`，或即時 schema 中語意更精確的欄位 |
| 屆數 | `屆數` |
| 身分 | `身份` |
| 履歷 | `履歷資料` |

若顧問公司與職稱只能寫入單一文字欄位，先依既有資料格式組合；格式不一致或無法唯一判斷時詢問使用者。

## 該屆資料表

該屆資料表由使用者每次提供，不固定記住。先 fetch schema，再對應常見語意：

| 資料語意 | 常見欄位 |
|---|---|
| 姓名 | `Name`、`姓名` |
| Google 帳號 | `Google 帳號`、`Email` |
| Google 名字 | `Google 名字` |
| Notion 帳號 | `Notion 帳號` |
| 財報狗帳號 | `財報狗網站帳號`、`財報狗帳號` |
| Discord ID | `Discord ID` |
| 系級或職稱 | `系級／職稱`、`系級`、`職稱` |
| 公司 | `公司`、`任職公司` |
| 屆數 | `類別`、`屆數` |
| 身分 | `身份`、`身分` |
| 履歷 | `履歷資料`、`履歷` |
| Notion 加入狀態 | `已加 Notion` |
| 合約狀態 | `合約書` |

理論上優先對應現有 schema。若同一語意有多個候選、缺少必要欄位或型別不符，停止整批並詢問，不自行改 schema。唯一例外是經使用者確認後新增明確的屆數選項。

## Discord 欄位

- 使用者只需提供 Discord ID。
- `Discord code` 是 Discord 的穩定數字使用者 ID，由富淼後續補上。
- 不把舊式 `username#5365` 的四位數辨識成 `Discord code`。
- 該屆資料表只有 `Discord ID` 時，完整保留使用者提供的字串。

## 寫入安全

- 不用空白覆蓋既有非空白值。
- 不依資料列順序或建立時間選擇衝突版本。
- 不以公開網路搜尋補齊個人資料。
- 不把 token、cookie、OAuth 憑證或個資匯出檔寫入 repository。
- 所有新增與更新都要在預覽後取得明確確認。
