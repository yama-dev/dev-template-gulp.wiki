### ユーザー独自の設定ファイルを作成

**出力フォルダを設定**  
`.config.json`
``` json
{
  "outputDirectory": ""
}
```

**BrowserSync立ち上げホストを設定**  
`.config.json`
``` json
{
  "host": ""
}
```

**EJS利用時の環境変数を設定**  
`.config.json`
``` json
{
  "ejs": {
    "site_title": "DEV TEMPLATE GULP",
    "site_url": "",
    "site_description": "",
    "site_copy": "",
    "pages": [
      {
        "name":"NEWS",
        "path":"/news/"
      },
      {
        "name":"ABOUT",
        "path":"/about/"
      },
      {
        "name":"CONTACT",
        "path":"/contact/"
      }
    ]
  }
}
```