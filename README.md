# 宏福苑民間檔案 · Wang Fuk Court Citizen Archive

**一個可追溯的集體記錄 · A traceable collective record**

2025 年 11 月 26 日大埔宏福苑五級火之後，市民自發建立咗大量檔案庫、資料庫、互助平台同悼念網站。
本計劃將呢啲**已考證嘅紀錄集中登錄**：每筆講明邊個做、係咩形式、講緊咩、幾時做、而家仲喺唔喺度。
本站唔重述災情、唔談是非——附可用性徽章與可查證連結，讓紀錄自己說話。

After the 26 November 2025 Wang Fuk Court fire, residents and citizens built archives, databases,
mutual-aid platforms and memorial sites. This project registers those records: who made each one,
what form it takes, what it covers, when, and whether it is still reachable.

---

## 現況 Contents

| | |
|---|---|
| 檔案來源 Archive sources | **124** |
| 社群行動 Civic actions | **78** |
| 總紀錄 Total records | **202** |
| 版本 Version | **v7 · 2026-08-21** |

### 來源類別 Source categories

| 編號字首 | 類別 | Category | 紀錄數 |
|---|---|---|---|
| `IND` | 民間・個人 | Individuals | 24 |
| `GRP` | 民間・社群 | Community groups | 37 |
| `EST` | 屋苑管治及承辦公司 | Estate governance & contracted firms | 3 |
| `GOV` | 公共機關 | Public authority | 27 |
| `MED` | 新聞及傳媒 | Journalism and media | 20 |
| `CIV` | 專業團體 | Professional and organised bodies | 5 |
| `ACA` | 學術及研究 | Academic and research | 7 |
| `REF` | 參考及保存機構 | Reference and preservation institution | 1 |

---

## ⛔ 本 repo **冇**咩 · What is deliberately **not** here

呢個 repo 係**展示層**：metadata、連結、方法論、網站程式碼。

**保存層（dark archive）永遠唔會入 repo**——WARC 全文擷取、第三方內容副本、
尋親及報平安等個人資料。原因有三：

1. **法律** — WARC 係第三方內容嘅完整複本。登錄描述性 metadata 同連結係一回事，
   公開重新發布人哋嘅全文係另一回事。
2. **倫理** — 本檔案嘅規則係：公開層只出 metadata 同連結；涉及個人資料嘅材料保存但永不發布。
3. **技術與不可逆** — Git 歷史係永久嘅。一經 commit，即使之後刪除，內容仍然留喺歷史入面。
   保存層一旦錯誤公開，收唔返。

保存層行 3-2-1：Internet Archive（異地引用層）＋ 自家 WARC 與 Proton Drive（自家保管層）
＋ 外置硬碟（實體層），全部有 SHA-256 fixity manifest。詳見 [`docs/methodology.md`](docs/methodology.md)。

The preservation layer — WARC captures, third-party full text, and any personal data —
is never committed here, for legal, ethical and irreversibility reasons. Git history is permanent.

---

## 檔案結構 Repository structure

```
index.html                     單一檔案網站（無外部依賴、無追蹤、無 cookies）
data/
  sources.json / .csv          來源登錄冊 124 筆（全欄位）
  civic_actions.json / .csv    公民行動登錄冊 78 筆
  vocabulary.json / .csv       受控字彙（來源／形式／主題／可用性／法律角色／記錄角色）
  id_crosswalk.csv             v6 → v7 編號對照
  WFC_registry_v7_2026-08-21.xlsx   試算表版本
  LICENSE-DATA.md              CC BY 4.0
docs/
  methodology.md               考證程序、可用性徽章、倫理規則、收錄範圍
  classification-system.md     三面向分類系統全文
  data-dictionary.md           每個欄位嘅意思
```

---

## 引用方式 How to cite

> 宏福苑民間檔案 Wang Fuk Court Citizen Archive (2026). *來源登錄冊及公民行動登錄冊
> Source & Civic Action Registry*, v7, 2026-08-21. CC BY 4.0.

引用個別紀錄請用編號（例如 `GRP-001`、`WFCA-027`）。**編號自 v7 起凍結**，
紀錄改分類都唔會改編號；舊編號保存於 `dcx_legacy_id` 欄同 `data/id_crosswalk.csv`。

---

## 更正與下架 Corrections & takedown

本檔案登錄嘅係他人嘅公開項目。如果你係其中一個項目嘅創建者：

- 資料有錯 → 開 [Issue](../../issues) 或者 email（見下），會即改並記入更新日誌
- 唔想被登錄 → 講一聲即除，唔會問點解

We register other people's public projects. Creators may request correction or removal at any time;
removal requests are honoured without question.

**聯絡 Contact**：`（上線前填）`

---

## 私隱 Privacy

本站**不設追蹤、不用 cookies、不記錄訪客**。檔案館唔監視讀者。
公開資料集內嘅個人電郵地址已隱去（避免被爬取）；項目自設嘅聯絡地址照留。

No tracking, no cookies, no visitor logs. Personal email addresses are redacted from the
public dataset; project contact addresses are retained.

---

## 授權 Licence

- **資料 Data**（`/data`）— [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **程式碼 Code**（`index.html` 等）— [MIT](LICENSE)

資料集記錄嘅係第三方資源嘅描述性 metadata 同連結，唔係嗰啲資源嘅內容本身；
各資源著作權屬其原創建者所有。
