# Proposal

## Why

`npm audit` 回報 mongoose 8.24.12 內附的 `mongodb@6.20.0` driver 有兩個漏洞：

- GHSA-qmhq-mh7j-xr7c（critical）：使用 `mongodb+srv://` 連線時，惡意的 SRV 紀錄可以把連線導向攻擊者的主機，TLS 也擋不住。只有 driver 7.8.0 以上有修補，6.x 沒有修補版。
- GHSA-77w5-j825-v4qm（high）：有設定 `timeoutMS` 時，逾時的連線會帶著還沒讀取的回應回到 pool，下一個操作可能收到別人的資料。修補版本是 6.22.0 或 7.8.0。

mongoose 8.x 最新版（8.24.13）的 driver 仍鎖在 `~6.20.0`，所以留在 8.x 修不掉。第一個使用修補版 driver 的版本是 `mongoose@9.12.0`（`mongodb ~7.8`），因此必須升到 mongoose 9。

## What Changes

- **BREAKING** `mongoose` ^8.24.12 → ^9.12.0，driver 會一起升到 mongodb 7.8 以上。下游專案的 model 和 middleware 寫法可能需要調整，例如 pre middleware 不再傳入 `next`。
- 重新產生 `package-lock.json`。已在副本中驗證，升級後 `npm audit --omit=dev` 回報 0 個漏洞。
- 套件版本 0.1.0 → 0.2.0。
- `README.md` 的 Dependencies 改為 `mongoose^9.12.0`，並新增 0.2.0 版本注意事項，列出下游專案升級時要檢查的 mongoose 9 / driver 7 破壞性變更。
- 修改 `runtime-compatibility` spec：mongoose 的版本要求從「8.x、下限 8.24.12」改為「9.x、下限 9.12.0」。

這次不處理的項目：
- `eslint` 相關漏洞：只出現在 devDependencies，不會隨套件發佈，之後另外處理。
- 本套件的程式碼（`app.js`、`lib/`、`app/extend/`、`config/`）：只用到 `connect`、`createConnection`、`connections`、`Schema`、`disconnect`，mongoose 9 沒有變更這些 API，預計不需要修改。

## Capabilities

### New Capabilities
（無）

### Modified Capabilities
- `runtime-compatibility`：「mongoose 維持 8.x 且含安全修補」requirement 改為依賴 mongoose 9.x、下限 ≥ 9.12.0。

## Impact

- **依賴**：`package.json`、`package-lock.json`
- **文件**：`README.md`
- **Spec**：`openspec/specs/runtime-compatibility/spec.md`（封存時同步）
- **下游專案**：
  - 升級到 0.2.0 後會改用 mongoose 9 與 mongodb driver 7，必須依照 mongoose 9 遷移指南檢查 model 和 middleware。
  - Node.js 要求不變：mongoose 9 需要 ≥ 20.19，本套件已要求 ≥ 22。
  - 還沒辦法升級的專案可以繼續使用 0.1.0，但要自行避開漏洞：改用 `mongodb://` 連線字串，並且不要設定 `timeoutMS`。
