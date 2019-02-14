### ユーザー独自の設定ファイルを作成

**出力フォルダを設定**  
`.config.json`
``` json
{
  "outputDirectory": ""
}
// ex. "build"
// スラッシュは不要
```

**BrowserSync立ち上げホストを設定**  
`.config.json`
``` json
{
  "host": ""
}
// ex. 192.1.1.1
```

**EJS利用時の環境変数を設定**  
`.config.json`
``` json
{
  "ejs": {
    "site_title": "DEV TEMPLATE GULP",
    "site_url": "https://github.com/yama-dev",
    "site_description": "FrontEndEngineer. yama-dev has 45 repositories available. Follow their code on GitHub.",
    "site_copy": "@コピーライト",
    "site_share_image": "https://github.com/yama-dev/share.png",
    "site_share_text": "シェアテキスト",
    "pages": [
      {
        "slug":"top",
        "name":"TOP",
        "path":"/"
      },
      {
        "slug":"news",
        "name":"NEWS",
        "path":"/news/"
      },
      {
        "slug":"about",
        "name":"ABOUT",
        "path":"/about/"
      }
    ]
  }
}
```