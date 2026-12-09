# runtime-compatibility Specification

## Purpose

定義 @mahudas/mongoose 支援的 Node.js 執行環境、相依的 mahudas 與 mongoose 版本範圍，以及隨套件發佈之 production 依賴需維持的安全基準。

## Requirements

### Requirement: 最低 Node.js 版本
套件 SHALL 宣告最低支援的 Node.js 版本為 22，讓下游專案安裝時可透過 npm 的 engines 檢查得知不相容的環境。

#### Scenario: 宣告 engines
- **WHEN** 讀取已發佈套件的 `package.json`
- **THEN** `engines.node` 為 `>=22`

#### Scenario: 發佈流程使用支援的 Node 版本
- **WHEN** 發佈流程執行安裝、測試與 `npm publish`
- **THEN** 使用的 Node.js 主版本 ≥ 22

### Requirement: 相容 mahudas 0.3
套件 SHALL 以 mahudas 0.3.x 作為依賴，並在 mahudas 0.3 的 plugin 載入機制下維持既有行為：設定載入後依 config 建立 mongoose 連線並載入 model、應用程式關閉前切斷連線、透過 `app.mongoose` 與 `ctx.mongoose` 存取 mongoose。

#### Scenario: 依賴版本範圍
- **WHEN** 讀取 `package.json` 的 dependencies
- **THEN** `mahudas` 的版本範圍允許 0.3.x 且不允許 0.2.x

#### Scenario: 以 plugin 載入後建立連線
- **WHEN** mahudas 0.3 應用程式啟用本 plugin 並完成 config 載入
- **THEN** 依 `config.mongoose` 的每一筆設定建立連線，並載入對應 `modelDir` 下的 model

#### Scenario: 關閉時切斷連線
- **WHEN** mahudas 0.3 應用程式觸發關閉流程
- **THEN** 本 plugin 在關閉前完成 mongoose 斷線

### Requirement: mongoose 維持 9.x 且含安全修補
套件 SHALL 依賴 mongoose 9.x，且最低版本 MUST 不低於 9.12.0，確保內附的 MongoDB driver 不低於 7.8.0，已包含 SRV 驗證（GHSA-qmhq-mh7j-xr7c）與 timeoutMS 連線回收（GHSA-77w5-j825-v4qm）的修補。

#### Scenario: 依賴版本範圍
- **WHEN** 讀取 `package.json` 的 dependencies
- **THEN** `mongoose` 的版本範圍下限 ≥ 9.12.0 且不允許 8.x 與 10.x

#### Scenario: 鎖定的 driver 版本
- **WHEN** 以 lock 檔安裝後執行 `npm ls mongodb`
- **THEN** mongoose 底下的 `mongodb` 版本 ≥ 7.8.0

### Requirement: production 依賴無已知漏洞
套件發佈時，鎖定的 production 依賴樹 MUST 不含已知漏洞；僅存在於 devDependencies 的漏洞不在此要求範圍。

#### Scenario: npm audit 檢查 production 依賴
- **WHEN** 以 lock 檔安裝後執行 `npm audit --omit=dev`
- **THEN** 回報 0 個漏洞

#### Scenario: Trivy 掃描 lock 檔
- **WHEN** 以 Trivy 對 `package-lock.json` 做 filesystem 掃描
- **THEN** 原報告中 koa、path-to-regexp、moment、qs、mongoose 的漏洞皆不再出現

### Requirement: 掃描報告不納入版本控制
Repo SHALL 忽略 Trivy 產生的掃描報告檔，避免掃描結果被提交。

#### Scenario: 產生報告後檢查 git 狀態
- **WHEN** 在專案根目錄產生 `trivy-fs-report.html`
- **THEN** `git status` 不會將該檔列為未追蹤檔案
