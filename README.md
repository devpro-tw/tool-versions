# tool-versions

公司工具的最新版號清單，供工具啟動時檢查是否有新版本。

- 本 repo **公開**，任何人不需登入即可讀取 `versions.json`。
- 只放：工具代號、版號、該版下載網址。**不放**程式、金鑰、內部主機、客戶或人員資訊。
- 下載網址指向私有 repo 的 release；沒有權限的人點下去會得到 404，網址本身不是憑證。

## 格式

```json
{
  "<工具代號>": { "version": "2.5", "url": "https://github.com/devpro-tw/<repo>/releases/download/<tag>/<檔名>.zip" }
}
```

## 發版時

各工具的打包腳本會印出要貼進 `versions.json` 的那一行；上傳 release 後更新此檔即可。
