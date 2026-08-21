# 欄位說明 · Data dictionary（v7）

`data/sources.json` 同 `data/sources.csv` 嘅欄位。受控字彙見 `data/vocabulary.csv`。

| 欄位 | 意思 |
|---|---|
| `dc_identifier` | 永久編號。字首＝資訊來源類別。凍結，唔隨分類改變。 |
| `dcx_legacy_id` | v6 及之前嘅舊編號（對照表見 data/id_crosswalk.csv）。 |
| `v3_source` | 資訊來源（受控字彙，每筆一個）。 |
| `v3_type` | 資料形式（受控字彙，每筆一個）。 |
| `v3_topics` | 主題焦點，0–2 個，以「; 」分隔。 |
| `v3_availability` | 可用性徽章：available／archived／unavailable／needs_check。 |
| `dcx_legal_role` | 法律角色，只有涉及法律程序嘅紀錄先有值。 |
| `dcx_record_role` | canonical 原始／mirror 鏡像／snapshot 快照／backup 備份。 |
| `dc_title` | 題名。以資源本身嘅題名為準。 |
| `dc_title_alternative` | 另一語言題名或描述式簡稱。 |
| `dc_type` | Dublin Core 資源類型（Collection／Text／Dataset／InteractiveResource／Software／MovingImage）。 |
| `dc_format` | 具體格式（website／database／press_release／academic_paper 等）。 |
| `dcx_platform` | 寄存平台（GitHub Pages／Vercel／Notion／機構自有網域等）。 |
| `dc_description` | 中文描述；「[EN]」之後為英文描述。 |
| `dc_subject` | 主題關鍵詞（自由詞）。 |
| `dc_creator` | 創建者，只錄自表身分；匿名者記作 [anonymous]。 |
| `dcx_creator_anonymity` | named／pseudonymous／anonymous_individual／anonymous_group／community_group／institutional。 |
| `dc_date_created` | 建立日期；「~」表示約數。 |
| `dc_date_modified` | 最後更新日期（如可考）。 |
| `dcx_date_certainty` | known／approximate／unknown。 |
| `dcx_status` | active／inactive／ongoing／dormant／self_sunset／vanished／taken_down／migrated／under_construction／unknown。 |
| `dc_language` | zh-HK／en 等。 |
| `dc_identifier_url` | 正式連結。多於一條時以「標籤 : URL / 標籤 : URL」表示。 |
| `dcx_contact` | 公開聯絡途徑；個人電郵已隱去。 |
| `dc_relation` | 與其他紀錄或版本嘅關係（引用編號）。 |
| `dcx_former_url` | 已失效嘅舊網址。 |
| `dcx_preservation_copy` | 保存副本連結（Wayback 快照等）。 |
| `dcx_last_verified` | 最後一次親身核實嘅日期。 |
| `dcx_verification` | 點樣核實——本檔案可信度嘅核心欄位。 |
| `dcx_discovery_source` | 呢筆紀錄點樣被發現。 |
| `dcx_notes` | 策展人備註：範圍說明、倫理判斷、待辦事項。 |

> `dcx_source_category` 等重複欄位為遷移期保留欄，值同 `v3_source`；
> `dcx_type_group`／`dcx_resource_type`／`dcx_content` 為 v2 舊分類殘留欄，新紀錄可為空。

## 公民行動登錄冊 `data/civic_actions.csv`

| 欄位 | 意思 |
|---|---|
| `id` | 行動編號 `WFCA-###` |
| `cat` | 行動類別（見 vocabulary） |
| `t` / `te` | 中文／英文題名 |
| `dz` / `de` | 中文／英文描述 |
| `act` | 行動者（只錄自表身分） |
| `loc` | 地點 |
| `d1` / `d2` | 開始／結束日期 |
| `st` | 生命周期：ongoing／completed／recurring／ceased／suppressed |
| `ev` | 證據連結 |
| `rel` | 關聯紀錄 |
| `cls` | citizen／borderline／institutional |
| `nz` | 備註 |