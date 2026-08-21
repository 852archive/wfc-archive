# 分類系統 · Classification system（v7 · 2026-08-21）

三面向、受控字彙、單一劃分原則。每筆紀錄：**一個來源、一個形式、0–2 個主題焦點**。

Three facets, controlled vocabulary, single principle of division: one source, one type, 0–2 topics.


## 一 · 資訊來源 SOURCE

邊個擁有、維護、出版或代表造成資源？每筆一個。

| 編號字首 | 代碼 | 中文 | English | 界定 |
|---|---|---|---|---|
| `IND` | `citizen_individual` | 民間・個人 | Individuals | An individual acting in a personal capacity — named, pseudonymous, partially identified or anonymous; whether or not connected to Tai Po. 以個人身份行動嘅一個人（具名、化名、部分自表或匿名，不論是否與大埔有關）。Registry records only self-disclosed identities/handles; third-party identifications are never transcribed. |
| `GRP` | `citizen_group` | 民間・社群 | Community groups | Informal collectives without institutional form: volunteer teams, memorial-page groups, student support crews, and emergent collective phenomena such as hashtag ecosystems and crowdsourced sheets. 未具機構形態嘅非正式集體：義工班底、悼念專頁團隊、學生支援站，以及 hashtag 生態、眾包表格等集體湧現現象。 |
| `EST` | `estate` | 屋苑管治及承辦公司 | Estate governance & contracted firms | All parties who govern the estate or were commissioned for its works: the Incorporated Owners, court-appointed administrator, property-management companies, consultant firms, main contractors, fire-services contractors and other commissioned companies. 屋苑管治及承辦各方：業主立案法團、委任管理人、物業管理公司、顧問公司、承建商、消防工程承辦商及其他受聘公司。Merged 2026-08-19 from estate + company_technical (curator decision). |
| `GOV` | `public_authority` | 公共機關 | Public authority | Government bureaux and departments, statutory bodies, independent commissions and courts. |
| `MED` | `media` | 新聞及傳媒 | Journalism and media | News organisations and media outlets publishing reporting, features, investigations or documentaries. |
| `CIV` | `civil_society` | 專業團體 | Professional and organised bodies | Named, structured non-state organisations: NGOs, community organisations, professional associations, unions and advocacy groups. 有名有形嘅組織：NGO、社區組織、專業公會、工會及倡議團體。Currently 1 record (WFC-010 Pro Bono HK); retained — professional bodies mostly appear in the civic-action layer as actors, and more source records are expected (Law Society helpline pages, HKBU Fact Check, Red Cross/UNICEF programme pages are candidates). Code remains civil_society. |
| `ACA` | `research` | 學術及研究 | Academic and research | Universities, research centres and individual scholars producing formal research outputs or curated datasets. |
| `REF` | `reference_preservation` | 參考及保存機構 | Reference and preservation institution | Libraries, archives, web-archiving services and open reference infrastructure custodians. |
| `UNK` | `unknown_collective` | 未明或集體維護 | Unknown or collectively maintained | Last resort: use only where no single accountable individual, group or organisation is named in the resource, its about pages or external coverage. |


## 二 · 資料形式 TYPE

資源以咩形式存在？每筆一個。

| 代碼 | 中文 | English | 界定 |
|---|---|---|---|
| `archives_collections` | 檔案及集藏 | Archives and collections | Preserved records or curated sets of materials; includes repositories, web archives and mirrors whose core function is custodial. |
| `databases` | 資料庫 | Databases | Structured data intended for search, query, comparison or reuse. |
| `registries_directories` | 名錄及目錄 | Registries and directories | Maintained lists of persons, cases, resources or links; navigation and overview are the main functions. |
| `maps` | 地圖 | Maps | Geographic, spatial or place-based resources, including interactive maps and static cartography. |
| `open_reference` | 開放百科及參考資料 | Open reference works | Background explanation or stable reference material rather than reporting outlets. |
| `images_audiovisual` | 圖像、相片及影音資源 | Images, photographs and audiovisual resources | Photo collections, standalone documentaries, video series, recorded sound and podcasts where the media object itself is the main draw. |
| `academic_publications` | 學術出版物 | Academic publications | Journal articles, preprints, theses and other formal scholarly publications. |
| `official_publications` | 官方出版物 | Official publications | Government or statutory reports, notices, submissions, hearing transcripts, legal frameworks and press statements. |
| `statistics_datasets` | 統計及數據集 | Statistics and datasets | Downloadable data, statistical tables, chart-led analyses and structured datasets. |
| `news_journalism` | 新聞報道 | News and journalism | News reports, features, investigations and media topic pages whose purpose is reporting and analysis in a news cycle. |
| `software_code` | 軟件及程式碼 | Software and code | Source code, tools, back-end services, re-implementations and application packages. |
| `web_comm_services` | 網站、工具及通訊服務 | Websites, tools and communication services | General sites, interactive tools, forms, social-media accounts, messaging channels and bots designed for ongoing communication, interaction or service delivery. |


## 三 · 主題焦點 TOPICAL FOCUS

資源講緊咩？每筆 0–2 個，可選。

| 代碼 | 中文 | English | 界定 |
|---|---|---|---|
| `event_chronology` | 事件記錄及時間線 | Event record & chronology | 大火及其前因後果的時間線、逐日或逐時記述，以及綜合事件紀錄彙編。Timelines, day-by-day or hour-by-hour narratives of the fire, its lead-up and immediate aftermath, and comprehensive event-record compilations. |
| `emergency_mutual_aid` | 緊急應對及互助 | Emergency response and mutual aid | Coordination of supplies, shelter, drivers, medical help and mutual-aid networks. |
| `care_health_welfare` | 照顧、健康及福利 | Care, health and welfare | Psychosocial care, counselling, welfare schemes, legal-aid support and long-term support services. |
| `people_testimony` | 人物、證言及日常經驗 | People, testimony and everyday life | First-person narratives, interviews and accounts of how residents and others experienced the fire and its aftermath. |
| `memorial_memory` | 悼念、哀傷及文化記憶 | Memorial, mourning and cultural memory | Vigils, rituals, memorial installations, creative works and practices of remembrance. |
| `investigation_evidence` | 調查、證據及解釋 | Investigation, evidence and explanation | Evidence compilations, technical analyses, reconstructions and visual investigations explaining mechanisms, causal chains and contributing factors. |
| `law_accountability` | 法律、問責及管治 | Law, accountability and governance | Legal proceedings, inquiries, institutional responses, accountability debates and proposed reforms. |
| `housing_rebuilding` | 房屋、維修及重建 | Housing, maintenance and rebuilding | Relocation and resettlement, buy-back schemes, original-site rebuilding debates, insurance and major-maintenance governance. |
| `fire_safety` | 火災、工程及安全 | Fire, engineering and safety | Fire-engineering, materials, alarms, evacuation, safety regulations and systemic lessons about fire safety. |
| `info_discourse` | 資訊、平台及公共討論 | Information, platforms and public discourse | Social-media mobilisation, information flows, censorship, mis/disinformation, platform design and public debate about the fire. |


## 可用性 AVAILABILITY

紀錄層標註，非公開篩選器。

| 代碼 | 中文 | English | 界定 |
|---|---|---|---|
| `available` | 可用 | Available | Live and accessible at the recorded URL. |
| `archived` | 已存檔 | Archived | No longer maintained or updating, but content remains accessible (or held in preservation copies). |
| `unavailable` | 已失效 | Unavailable | Vanished or taken down; preservation copies may exist. |
| `needs_check` | 待檢查 | Needs check | Accessibility not yet confirmed; editor attention required. Record-level badge only — never a public browse filter. |


## 法律角色 LEGAL ROLE

涉及法律程序嘅紀錄先標。

| 代碼 | 中文 | English | 界定 |
|---|---|---|---|
| `legislation` | 立法 | Legislation | Laws, bills and legislative frameworks connected to the fire. |
| `litigation_or_proceedings` | 訴訟或程序 | Litigation / proceedings | Prosecutions, court cases and formal legal proceedings. |
| `inquest_or_inquiry` | 死因研訊或調查 | Inquest / inquiry | Coroner inquests, commissions and formal inquiries (incl. the Independent Committee). |
| `regulatory_enforcement` | 監管及執法 | Regulatory enforcement | Regulator investigations and enforcement actions (e.g. Competition Commission). |
| `legal_support` | 法律支援 | Legal support | Legal-aid and pro bono support services for affected persons. |


## 記錄角色 RECORD ROLE

原始／鏡像／快照／備份。

| 代碼 | 中文 | English | 界定 |
|---|---|---|---|
| `canonical` | 原始記錄 | Canonical record | The primary, original instance of the resource. |
| `mirror` | 鏡像 | Mirror | A read-only mirror maintained separately from the original. |
| `snapshot` | 快照 | Snapshot | A point-in-time capture (e.g. WARC/WACZ). |
| `backup` | 備份 | Backup | A backup copy of another party's materials. |


## 公民行動類別 ACTION CATEGORY

行動登錄冊專用。

| 代碼 | 中文 | English | 界定 |
|---|---|---|---|
| `citizen_archive` | 檔案 |  | 檔案 — citizen-built archives/databases (cross-referenced to citizen_archive_registry). |
| `onsite_support` | 物資站 |  | 物資站 — physical relief: supply stations, transport, meals, shelters, blood, animals. |
| `specialist_support` | 專業支援 |  | 專業支援 — professional volunteering: legal, medical/psych, TCM, tech, tutoring, funerary. |
| `activism` | 聯署・問責 |  | 聯署・問責 — petitions, open letters, document-digging, owners' actions, and their suppression. |
| `social_media` | 文宣・網上動員 |  | 文宣・網上動員 — online mobilisation, counter-narratives, crowdfunding, fact-checking. |
| `memorialisation` | 悼念 |  | 悼念 — tributes, vigils (HK + diaspora), memorial objects, anniversaries. |


## 行動狀態 ACTION LIFECYCLE

行動登錄冊專用。

| 代碼 | 中文 | English | 界定 |
|---|---|---|---|
| `completed` |  |  | Action concluded (refers to the action, not its success). |
| `ongoing` |  |  | Action still running as of last verification. |
| `recurring` |  |  | Repeats on a cycle (anniversaries etc.). |
| `ceased` |  |  | Wound down by its own actors. |
| `suppressed` |  |  | Halted by external pressure (takedown, arrest, order, summons). |


---

## 分類口訣 Curatorial tests

- **能力測試 Capacity test** — 個人／非正式身分做嘅 → 民間；具名機構做嘅 → 專業團體。睇嘅係做嗰陣嘅身分，唔係佢平日份工。
- **維護者非主體 Maintainer, not subject** — 分類跟**邊個維護**呢個資源，唔跟資源講緊邊個。報道政府嘅新聞係「新聞及傳媒」，唔係「公共機關」。
- **形式唔可以編碼狀態 Form must not encode status** — 「已失效」係可用性，唔係一種資料形式。
- **集體湧現 → 社群 Emergent collectives** — hashtag 生態、無名協作維護嘅資源歸「民間・社群」。
- **編號唔可變 Identifiers are frozen** — 改分類唔改編號。編號係永久識別碼，唔係分類標籤。
- **類別要有紀錄先存在 Categories earn their existence** — 冇紀錄嘅類別唔設。
- **退檔要留紀錄 Deaccession with a record** — 移除紀錄要寫低理由同承接紀錄。
