# Tasks

## 1. 升級 mongoose 與套件版號

- [x] 1.1 `package.json` 將 `mongoose` 改為 `^9.12.0`、`version` 改為 `0.2.0`，執行 `npm install` 重新產生 lock；以 `npm ls mongoose mongodb` 確認 mongoose ≥ 9.12.0、mongodb ≥ 7.8.0
- [x] 1.2 執行 `npm audit --omit=dev`，確認回報 0 個漏洞；`npm ls eslint` 確認 eslint 仍為 8.x（不處理 dev 漏洞）
- [x] 1.3 確認本套件程式碼不需修改：`npx eslint .` 通過；`node -e "require('./app.js')({ on() {} })"` 載入時不報錯；在 scratchpad 建立 README 範例 model，以 `lib/model_loader.js` 搭配 `mongoose.createConnection()`（不連線）載入，確認回傳的 model 名稱與 schema 正確

## 2. 文件

- [x] 2.1 `README.md` 的 Dependencies 改為 `mongoose^9.12.0`；新增「0.2.0 版本注意事項」，說明會一起升級 mongoose 9 / mongodb driver 7 的原因（兩個 GHSA），列出遷移檢查清單（pre middleware 不再有 `next`、不支援 `isAsync`、callback 風格的 method 不觸發 hook、update pipeline 預設拋錯、index 不支援 `background`、UUID 改為 `bson.UUID`、移除 `useNewUrlParser` / `useUnifiedTopology`），附上官方遷移指南連結，並說明留在 0.1.0 時的緩解方式（改用 `mongodb://`、不要設定 `timeoutMS`）；核對內容與 `package.json` 一致

## 3. 整合驗收

- [x] 3.1 刪除 `node_modules` 後以 `npm ci` 重新安裝，再次執行 `npm audit --omit=dev`（0 漏洞）、`npm ls mongodb`（≥ 7.8.0）、`npx eslint .`（通過）
- [x] 3.2 （若本機有 Trivy）執行 `trivy fs --scanners vuln package-lock.json`，確認沒有 mongodb、mongoose 的漏洞；沒有 Trivy 就記錄改以 npm audit 結果代替
  - 紀錄：本機沒有安裝 Trivy，改以 `npm audit --omit=dev` 的結果代替（0 個漏洞，mongoose 9.13.3 / mongodb 7.9.1）
- [x] 3.3 （若本機有 MongoDB）以 standalone 模式（`npm run mahudas`，config 指向本機 MongoDB）啟動，確認 console 出現 `[mongoose] conn-0 connected`，結束程序時出現 `Mongoose destroyed`；沒有 MongoDB 就記錄略過原因
  - 紀錄：本機沒有安裝 MongoDB，改用暫時的 Docker container（`mongo:8`，port 27018）和暫時的 `config/config.smoketest.js`，以 `APP_ENV=smoketest` 啟動 standalone。確認出現 `conn-0 connected`，送出 SIGINT 後出現 `Mongoose destroyed`。測試結束後已刪除暫時的 config 並停止 container

## Workflow follow-up

- 審閱並提交變更後，執行 `/opsx:archive` 封存本提案，把 spec delta 同步到 `openspec/specs/runtime-compatibility/spec.md`。
- 建立 GitHub release，觸發 npm-publish workflow 發佈 `@mahudas/mongoose@0.2.0`。
- 通知下游專案依照 README 的檢查清單遷移。
