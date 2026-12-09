# Spec Delta

## RENAMED Requirements

- FROM: `### Requirement: mongoose 維持 8.x 且含安全修補`
- TO: `### Requirement: mongoose 維持 9.x 且含安全修補`

## MODIFIED Requirements

### Requirement: mongoose 維持 9.x 且含安全修補
套件 SHALL 依賴 mongoose 9.x，且最低版本 MUST 不低於 9.12.0，確保內附的 MongoDB driver 不低於 7.8.0，已包含 SRV 驗證（GHSA-qmhq-mh7j-xr7c）與 timeoutMS 連線回收（GHSA-77w5-j825-v4qm）的修補。

#### Scenario: 依賴版本範圍
- **WHEN** 讀取 `package.json` 的 dependencies
- **THEN** `mongoose` 的版本範圍下限 ≥ 9.12.0 且不允許 8.x 與 10.x

#### Scenario: 鎖定的 driver 版本
- **WHEN** 以 lock 檔安裝後執行 `npm ls mongodb`
- **THEN** mongoose 底下的 `mongodb` 版本 ≥ 7.8.0
