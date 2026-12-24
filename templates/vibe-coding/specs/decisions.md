# decisions.md

## 這份文件做什麼

- 用來記錄此產品專案的重要決策
- 這份文件不只記結論，也要記為什麼做這個決定
- 若之後有人質疑某個方向，應優先回來查看是否已有決策紀錄
- 每個項目以 `### <ID> <名稱>` 為標題；ID 為 `DEC-<YYYYMMDD>-<人員代號>`，規則見 `AGENTS.md` 的 ID 規則，跨檔引用一律用 ID；舊有沒有 ID 的決策保持有效
- 狀態固定值：`proposed`（待確認）、`accepted`（已確認）、`revision_needed`（需修訂）、`deprecated`（不再採用）；使用者確認後才可寫 `accepted`
- 若決策知情接受未來代價，`incurred_debt_refs` 填對應的 debt ID，不可只寫在「影響」；沒有則寫 `-`

## 不知道怎麼開始時

- 可以先從「哪些事情我們已經做了選擇，而且以後很可能會被問為什麼」開始想
- 常見內容包含：
  - 架構切分方式
  - 流程設計取捨
  - 規則限制原因
  - 外部依賴選擇原因
- 若還是不確定，可先回頭看 `0_project.md`、`boundaries.md`、`rules.md`，把那些有明顯取捨的地方整理成決策

### 可直接請 AI 協助的 Prompt

> 請根據我的 `0_project.md`、`boundaries.md`、`rules.md`、`flows.md`，幫我整理出此專案目前已經做出的重要決策。每個決策請包含「狀態」、「決策內容」、「原因」、「影響」、「incurred_debt_refs」、「更新日期」，並避免寫成純進度紀錄。

## 範例

### DEC-20260505-alice 採用單一產品專案結構

- 狀態：accepted
- 決策內容：使用單一產品專案作為主要開發與交接單位
- 原因：降低初期協作複雜度，避免多 repo 管理成本
- 影響：後續文件、handoff、spec 都跟著同一個專案走
- incurred_debt_refs：-
- 更新日期：2026-05-05

### DEC-20260505-alice-2 先定義核心行為再補細部行為

- 狀態：accepted
- 決策內容：`behaviors.md` 先只記錄最重要、最影響狀態的行為
- 原因：避免過早把 spec 寫得過細
- 影響：後續可按需求再擴充細部行為
- incurred_debt_refs：DEBT-20260505-alice
- 更新日期：2026-05-05

## 空白模板

```md
### DEC-<YYYYMMDD>-<人員代號> 決策名稱

- 狀態：
- 決策內容：
- 原因：
- 影響：
- incurred_debt_refs：
- 更新日期：
```

## 正式資料

### DEC-<YYYYMMDD>-<人員代號> 決策名稱

- 狀態：
- 決策內容：
- 原因：
- 影響：
- incurred_debt_refs：
- 更新日期：

### DEC-<YYYYMMDD>-<人員代號> 決策名稱

- 狀態：
- 決策內容：
- 原因：
- 影響：
- incurred_debt_refs：
- 更新日期：
