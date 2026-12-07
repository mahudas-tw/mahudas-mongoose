# Proposal

## Why

Trivy 掃描 `package-lock.json` 找到 20 個漏洞，其中有 2 個 CRITICAL：koa 的 CVE-2025-25200 和 mongoose 的 CVE-2026-125120。koa、path-to-regexp、moment、qs 都是透過 `mahudas@0.2.x` 間接安裝的。mahudas 已經發佈 0.3.0 修補這些依賴，而 mongoose 是本套件的直接依賴，必須自己升級。另外 CI 仍在使用已經 EOL 的 Node 16，所以這次一併提高最低 Node 版本。

## What Changes

- `mahudas` ^0.2.0 → ^0.3.0，下列漏洞會一起修掉：
  - koa 2.14.2 → 3.x：CVE-2025-25200、CVE-2026-27959、CVE-2025-32379、CVE-2025-8129
  - path-to-regexp 6.2.1 → 8.x：CVE-2024-45296
  - moment 2.29.4 → ≥ 2.31.0：CVE-2026-17495
- `mongoose` ^8.2.0 → ^8.24.12，維持 8.x 主版本。這會修掉報告中全部 9 個 mongoose 漏洞，其中版本要求最高的是 8.24.10。
- 重新產生 `package-lock.json`，讓間接依賴的 `qs` 從 6.11.2 升到 ≥ 6.16.1，修掉 CVE-2025-15284、CVE-2026-110816、CVE-2026-82417、CVE-2026-8723、CVE-2026-2391。
- **BREAKING** `package.json` 新增 `engines.node: ">=22"`，最低支援 Node.js 22。
- `npm-publish` workflow 從 Node 16 改為 22，並把 `actions/checkout`、`actions/setup-node` 升到 v4。
- `.gitignore` 加入 Trivy 報告檔（`trivy-*-report.html`），避免把掃描結果提交進 repo。
- 套件版本 0.0.3 → 0.1.0，README 更新依賴版本與 Node 版本需求。

這次不處理的項目：
- `eslint` 8 → 10：目前還有 6 個 moderate 漏洞，但都只出現在 devDependencies，不會隨套件發佈。`eslint-config-airbnb-base` 不支援 ESLint 9 以上的版本，必須另外規劃改用 flat config。
- `mongoose` 9.x：屬於 major 升級，會影響下游專案的 model 與 middleware 寫法，之後再另外評估。
- 本套件的程式碼（`app.js`、`lib/`、`app/extend/`、`config/`）：mahudas 0.3.0 的 plugin 介面沒有改變，這些檔案不需要修改。

## Capabilities

### New Capabilities
- `runtime-compatibility`：本套件支援的 Node.js 執行環境、所需的 mahudas 和 mongoose 版本範圍，以及 production 依賴的安全基準。

### Modified Capabilities
（無，目前 `openspec/specs/` 中沒有既有 spec）

## Impact

- **依賴**：`package.json`、`package-lock.json`
- **CI**：`.github/workflows/npm-publish.yml`
- **Repo 設定**：`.gitignore`
- **文件**：`README.md`
- **下游專案**：
  - Node.js 必須 ≥ 22。
  - 會一起升級到 mahudas 0.3.0，要遵循 0.3.0 的遷移說明，包括 koa 3 和 `@koa/router` 的路由語法。
  - mongoose 只在 8.x 內升級，model 寫法不用改。
