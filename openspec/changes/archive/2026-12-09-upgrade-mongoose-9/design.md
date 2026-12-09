# Design

## Context

- 升級動機見 proposal.md 的 Why。
- 本套件用到的 mongoose API 只有 `mongoose.connect`、`mongoose.createConnection`、`mongoose.connections`、`mongoose.Schema`、`mongoose.disconnect`，以及下游 model 檔案裡的 `conn.model`。mongoose 9 遷移指南沒有列出這些 API 的變更。
- `config/config.default.js` 的預設 options 是 `maxPoolSize`、`minPoolSize`、`autoIndex`、`autoCreate`、`socketTimeoutMS`。mongoose 9 遷移指南和 driver 7 變更說明都沒有提到這些 option 有變。
- 已經在 scratchpad 副本中把 `mongoose` 改成 `^9.12.0` 並安裝。結果解析到 `mongoose@9.13.3`、`mongodb@7.9.1`，`npm audit --omit=dev` 回報 0 個漏洞，`mahudas@0.3` 也沒有 peer 衝突。
- 實際影響主要落在下游專案。mongoose 9 對下游影響較大的變更有：pre middleware 不再傳入 `next`、不再支援 `isAsync` middleware、callback 風格的自訂 method 不會觸發 hook、update pipeline 預設會拋錯、index 不再支援 `background` 選項、UUID 改為 `bson.UUID` 物件、`Model()` 第 3 個參數不再接受 boolean。driver 7 則移除了 `useNewUrlParser`、`useUnifiedTopology` 等已經沒有作用的 option。

## Goals / Non-Goals

**Goals:**
- 讓 production 依賴樹裡的 mongodb driver ≥ 7.8.0，修掉兩個漏洞。
- 本套件的程式碼不需修改就能在 mongoose 9 下運作。
- 在 README 給下游專案一份明確的遷移檢查清單。

**Non-Goals:**
- 不修改或轉換下游專案的 model 與 middleware，由各專案自行遷移。
- 不新增自動化測試框架，`npm test` 維持現狀。
- 不處理 devDependencies（eslint）的漏洞。

## Decisions

### D1：版本範圍定為 `^9.12.0`
- 9.12.0 是第一個依賴 `mongodb ~7.8` 的版本，也就是最低的安全版本。依照使用者指定，以它作為下限。
- 使用 caret 範圍。實際安裝時 lock 會解析到當下最新的 9.x（目前是 9.13.3），下游專案也可以取得後續的 9.x 修補。
- 替代方案：`^9.13.3`。下限會比必要的高，對下游的約束較多，所以不採用。

### D2：不用 `overrides` 讓 mongoose 8 搭配新版 driver
- `mongodb@6.22` 只修得了 timeoutMS 那個漏洞，SRV 漏洞在 6.x 沒有修補。
- mongoose 8 官方不支援 `mongodb@7`，強制覆寫很可能出現執行期錯誤，而且 `overrides` 對下游安裝不一定生效。

### D3：套件版本 0.1.0 → 0.2.0
- 下游會一起升級 mongoose 的 major 版本，屬於破壞性變更。0.x 階段以 minor 版號表示，和 0.1.0 的做法一致。

### D4：README 以檢查清單呈現遷移重點，並附上官方連結
- 列出上面 Context 提到的高影響變更，再附上 mongoose 官方遷移指南（https://mongoosejs.com/docs/migrating_to_9.html），避免 README 和官方文件不同步。
- 寫法比照現有的「0.1.0 版本注意事項」區塊，並說明無法升級的專案可以留在 0.1.0，以及要怎麼自行避開漏洞。

## Risks / Trade-offs

- [下游 model 使用 `next()` 等舊寫法，升級後執行出錯] → 用 0.2.0 版號和 README 檢查清單告知；需要時可以把本套件鎖回 0.1.0。
- [driver 7 行為改變，例如連線時一定會做 handshake] → 本套件不碰這部分，交給下游依官方說明驗證；如果本機有 MongoDB，用 standalone 模式做連線煙霧測試。
- [專案沒有自動化測試] → 改用 `npx eslint .`、`require('./app.js')` 載入檢查、以 README 範例 model 透過 `model_loader` 實際載入，以及（可行時）連本機 MongoDB 的手動測試來驗收。

## Migration Plan

1. 合併後發佈 `@mahudas/mongoose@0.2.0`。
2. 下游專案依 README 的檢查清單和 mongoose 9 遷移指南調整 model 與 middleware，再升級本套件。
3. Rollback：下游把本套件鎖回 0.1.0 即可。這時應改用 `mongodb://` 連線字串，並且不要設定 `timeoutMS`，以避開漏洞。
