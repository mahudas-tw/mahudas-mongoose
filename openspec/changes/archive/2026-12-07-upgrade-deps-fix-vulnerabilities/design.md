# Design

## Context

- 本套件是 mahudas plugin，程式只有 `app.js`、`lib/mongoose_con.js`、`lib/model_loader.js`、`app/extend/{application,context}.js`、`config/config.default.js`。
- 依賴 mahudas 的介面：`app.js` 匯出 `(app) => {}`、`configDidLoad` 與 `beforeClose` 事件、`app/extend/application.js` / `context.js` 擴充、`app.appInfo.root`、`app.config.mongoose`。
- 已檢視 mahudas 0.3.0 原始碼（`lib/class/mahudas_class.js`、`app_container_class.js`、`loader/mixin/extend.js`），上述介面皆未改變；0.3.0 的 BREAKING 集中在 koa 3、`@koa/router` 路由語法與 Node ≥ 20，不涉及本 plugin 使用的部分。
- 弱點來源：koa / path-to-regexp / moment / qs 皆為 mahudas 的 transitive 依賴；mongoose 為直接依賴（lock 中為 8.21.1）。
- 現行 CI（`npm-publish.yml`）使用 Node 16 與 `actions/*@v3`。

## Goals / Non-Goals

**Goals:**
- 以最小變動修掉 Trivy 報告中全部 production 依賴漏洞。
- 本套件原始碼不需修改即可在 mahudas 0.3 下運作。

**Non-Goals:**
- 不調整 mahudas 在 `dependencies` 的定位（例如改為 peerDependency），維持現況。
- 不新增自動化測試框架（目前 `npm test` 為空實作）。

## Decisions

### D1：mongoose 升至 ^8.24.12，不升 9.x
- 8.24.12 為 8.x 最新版，涵蓋報告中所有 mongoose CVE（最高要求 8.24.10）。
- 替代方案：升 9.13.2。major 升級會影響下游專案的 model / middleware，需另行評估，故排除。

### D2：以 `npm audit fix` 處理 qs，而非 `overrides`
- qs 經 `koa-bodyparser@4.4.1 → co-body@6.1.0 → qs@^6.5.2`，範圍本就允許修補版，只是被舊 lock 鎖在 6.11.2。重新解析 lock 即可升到 6.17.1。
- 替代方案：在 `package.json` 加 `overrides`。會對下游安裝產生額外約束且日後需手動移除，沒有必要。
- 已在 scratchpad 副本驗證：升級 + `npm audit fix` 後 `npm audit --omit=dev` 為 0。

### D3：最低 Node 22，僅以 `engines` 宣告
- 使用者指定最低 22（高於 mahudas 0.3 要求的 20）。以 `engines.node: ">=22"` 宣告；不另加 `.npmrc engine-strict`，避免強迫下游安裝失敗以外的行為改變。
- CI 發佈流程改用 Node 22，`actions/checkout`、`actions/setup-node` 升到 v4（v3 基於已淘汰的 Node 16 runtime）。

### D4：`.gitignore` 以 pattern 忽略 Trivy 報告
- 使用 `trivy-*-report.html`，涵蓋 `trivy-fs-report.html` 以及日後可能產生的其他掃描類型（例如 image）。
- 現有的 `trivy-fs-report.html` 為未追蹤檔，加入 ignore 後保留在本機，不需刪除。

### D5：套件版本 0.0.3 → 0.1.0
- 提高最低 Node 版本與 mahudas 0.3 皆屬破壞性變更；0.x 階段以 minor 表示。

## Risks / Trade-offs

- [下游專案仍在 mahudas 0.2 / Node < 22] → 透過 0.1.0 版號與 README 說明告知；需要舊環境者可續用 0.0.3。
- [mongoose 8.21 → 8.24 之間的行為微調] → 同 major 內升級，依 mongoose 慣例不含破壞性變更；以 README 範例的 model 寫法在副本中確認可正常載入。
- [專案無自動化測試，無法完整驗證連線行為] → 以 eslint、`require('./app.js')` 載入檢查與（若可行）連到本機 MongoDB 的手動煙霧測試作為驗收。
- [devDependencies 仍有 6 個 moderate 漏洞（eslint 8 相關）] → 不隨套件發佈，另開提案處理 ESLint 10 遷移。

## Migration Plan

1. 合併後發佈 `@mahudas/mongoose@0.1.0`。
2. 下游專案：升級 Node 至 22+、mahudas 至 0.3.x（依其遷移說明調整路由與 koa 3 API），再升級本套件。
3. Rollback：下游將本套件版本鎖回 0.0.3 即可。
