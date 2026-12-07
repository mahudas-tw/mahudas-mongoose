# Tasks

## 1. 升級依賴與修補弱點

- [x] 1.1 `package.json` 將 `mahudas` 改為 `^0.3.0`、`mongoose` 改為 `^8.24.12`，執行 `npm install`；以 `npm ls mahudas mongoose koa path-to-regexp moment` 確認為 0.3.x / 8.24.12+ / koa 3.x / path-to-regexp 8.x / moment ≥ 2.31.0
- [x] 1.2 執行 `npm audit fix`（不加 `--force`）重新解析 lock，`npm ls qs` 確認 qs ≥ 6.16.1，且 `npm audit --omit=dev` 回報 0 個漏洞
- [x] 1.3 確認 eslint 仍為 8.x 且 `npx eslint .` 通過；`node -e "require('./app.js')({ on() {} })"` 可正常載入不報錯

## 2. Node 版本與套件版號

- [x] 2.1 `package.json` 新增 `"engines": { "node": ">=22" }`，`version` 改為 `0.1.0`，執行 `npm install` 同步 lock 的 root 資訊；以 `node -p "require('./package.json').engines"` 驗證
- [x] 2.2 `.github/workflows/npm-publish.yml` 兩個 job 的 `node-version` 改為 22，`actions/checkout`、`actions/setup-node` 升至 `@v4`，檔案最上方補上用途說明註解；以 YAML 解析（`node -e` 或 `npx js-yaml`）確認格式正確

## 3. Repo 設定與文件

- [x] 3.1 `.gitignore` 加入 `trivy-*-report.html`（附說明註解），`git status --short` 確認 `trivy-fs-report.html` 不再列為未追蹤
- [x] 3.2 `README.md` 的 Dependencies 更新為 `mahudas ^0.3.0`、`mongoose ^8.24.12`，新增 Node.js ≥ 22 需求，並說明 0.1.0 需搭配 mahudas 0.3（下游需依 mahudas 遷移說明調整），確認內容與 `package.json` 一致

## 4. 整合驗收

- [x] 4.1 刪除 `node_modules` 後以 `npm ci` 重新安裝，再次執行 `npm audit --omit=dev`（0 漏洞）與 `npx eslint .`（通過）
- [x] 4.2 （若本機有 Trivy）執行 `trivy fs --scanners vuln package-lock.json`，確認原報告中 koa、path-to-regexp、moment、qs、mongoose 的漏洞皆已消失；無 Trivy 則記錄以 npm audit 結果代替
- [x] 4.3 （若本機有 MongoDB）以 mahudas 0.3 standalone 模式（`npm run mahudas`，config 指向本機 MongoDB）啟動，確認 console 出現 `[mongoose] conn-0 connected`，結束程序時出現 `Mongoose destroyed`；無 MongoDB 則記錄略過原因

## Workflow follow-up

- 審閱並提交變更後，執行 `/opsx:archive` 封存本提案。
- 發佈 `@mahudas/mongoose@0.1.0`（建立 GitHub release 觸發 npm-publish workflow）。
- 另開提案處理 ESLint 10 / flat config 遷移，以清除 dev-only 弱點。
