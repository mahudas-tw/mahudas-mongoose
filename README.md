# @mahudas/mongoose
Mongoose plugin for Mahudas.

## Dependencies
+ Node.js >= 22
+ mahudas^0.3.0
+ mongoose^9.12.0

> **0.2.0 版本注意事項**  
> 從 0.2.0 開始，mongoose 升級為 9.x，底層的 MongoDB driver 也一起升到 7.x。這是為了修補 driver 6.x 的兩個漏洞：
> [GHSA-qmhq-mh7j-xr7c](https://github.com/advisories/GHSA-qmhq-mh7j-xr7c)（使用 `mongodb+srv://` 時，連線可能被導向攻擊者的主機）與
> [GHSA-77w5-j825-v4qm](https://github.com/advisories/GHSA-77w5-j825-v4qm)（設定 `timeoutMS` 時，可能收到其他操作的回應）。  
> 本套件的設定方式和 model 寫法不變，但 Application 的 model 和 middleware 需要依 [mongoose 9 遷移指南](https://mongoosejs.com/docs/migrating_to_9.html) 檢查，常見的調整有：
> + `pre` middleware 不再傳入 `next`，請改用 async function，或回傳 Promise、直接 throw 錯誤
> + 不再支援 `isAsync` middleware（`function (next, done)`）
> + 使用 callback 風格的自訂 method / static 不會觸發 middleware，請改成 async 或回傳 Promise
> + `updateOne()`、`updateMany()`、`findOneAndUpdate()` 使用 update pipeline（陣列）時預設會拋錯，需要時請加上 `{ updatePipeline: true }`
> + `schema.index()` 不再支援 `background` 選項
> + UUID 欄位的值改為 `bson.UUID` 物件，不再是字串
> + 連線 options 移除了 `useNewUrlParser`、`useUnifiedTopology`
>
> 若暫時無法升級，可以把本套件鎖定在 0.1.0，但請改用 `mongodb://` 連線字串（不要用 `mongodb+srv://`），並且不要設定 `timeoutMS`，以避開上述漏洞。

> **0.1.0 版本注意事項**  
> 從 0.1.0 開始，最低支援 Node.js 22，並改為搭配 mahudas 0.3（底層升級為 koa 3 與 @koa/router）。  
> 升級前請先依 mahudas 0.3 的遷移說明調整 Application（路由語法、koa 3 移除的 API 等）。  
> 若仍需在 mahudas 0.2 或 Node.js 22 以下的環境使用，請將本套件鎖定在 0.0.3。

## 使用
### Standalone
```console
npm i
npm run mahudas
```

### As a plugin
如同一般的plugin，透過npm安裝之後，在Application的plugin.env.js裡設定啟用。  

```console
npm i @mahudas/mongoose -s
```
```js
// config/plugin.deafult.js
module.exports = {
  mongoose: {
    enable: true,
    package: '@mahudas/mongoose',
  },
}
```

## 設定
```js
// config/config.default.js
module.exports = {
  mongoose: {
    uri: 'mongodb-connection-string',
    options: {
      maxPoolSize: 10,
      minPoolSize: 1,
      autoIndex: true,
      autoCreate: true,
      socketTimeoutMS: 30000,
    },
    modelDir: 'app/model',
  }
}
```
參數 | 說明
--- | ---
uri | 連線MongoDB的字串
options | (非必須) mongoose的參數，可直接參考mongoose文件
modelDir | model放置的目錄，系統會去掃描這個目錄之下的所有檔案與子目錄，若是檔案或目錄開頭是dash(-)，則會被忽略不掃描

### 多資料庫連線
@mahudas/mongoose 也可以允許多個MongoDB的連線，只要把config裡的mongoose改成陣列就可以：
(需注意兩個資料庫的modelDir通常會是不同路徑)
```js
// config/config.default.js
module.exports = {
  mongoose: [
    {
      uri: 'first one',
      modelDir: 'app/model/first',
    },
    {
      uri: 'second one',
      modelDir: 'app/model/second',
    }
  ]
}
```

## model的寫法
接收conn與Schema兩個參數，回傳model。
```js
module.exports = (conn, Schema) => {
  const schema = new Schema({
    email: { type: String, index: true },
  });

  const model = conn.model('users', schema);
  return model;
}
```

## 取用model
@mahudas/mongoose 針對 application 與 context 進行了擴充，可以透過app.mongoose 或 ctx.mongoose 進行操作。  
model被載入後，會被儲存在mongoose.models裡，命名則是與model的命名一致，例如有個model是：
```js
const model = conn.model('users', schema);
```
則可以用以下方式取得model：
```js
const Users = app.mongoose.models.users;
await Users.findOne({});
```

### 多個資料庫連線的情況
如果有多個資料庫連線，基本上每個connection都會被儲存在mongoose.connections裡，這是一個陣列。  
因此，如果要存取第二個資料庫的model：
```js
const Users = app.mongoose.connections[1].models.users;
await Users.findOne({});
```