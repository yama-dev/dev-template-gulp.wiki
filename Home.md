## ユーザー独自の設定ファイルを作成

**出力フォルダを設定**  
`.config.json`
``` json
{
  "outputDirectory": ""
}
// ex. "build/"
// 末尾にスラッシュを付ける
```

**BrowserSync立ち上げホストを設定**  
`.config.json`
``` json
{
  "host": ""
}
// ex. 127.0.0.1:3000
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
        "slug":"",
        "name":"TOP",
        "path":"/",
        "message":"this is top page !"
      },
      {
        "slug":"news",
        "name":"NEWS",
        "path":"/news/",
        "message":"this is news page !!"
      },
      {
        "slug":"news/detail",
        "name":"NEWS - detail",
        "path":"/news/detail/",
        "message":"this is news detail page !!!"
      },
      {
        "slug":"about",
        "name":"ABOUT",
        "path":"/about/",
        "message":"this is about page !!"
      }
    ]
  }
}
```

---

**サンプル**  
`.config.json`
``` json
{
  "inputDirectory": "src/",
  "outputDirectory": "dist/",
  "host": "",
  "sourcemaps": false,
  "webpack": false,
  "php": false,
  "twig": false,
  "webpackConfig": "webpack.config.js",
  "ejs": {
    "site_title": "",
    "site_url": "",
    "site_description": "",
    "site_copy": "",
    "site_share_image": "",
    "site_share_text": "",
    "pages": []
  }
}
```

---

Sassの出力オプション

``` json
{
  "cssMin": false,
  "cssSortPropaty": true,
  "cssMergeMediaQuery": true,
}
```

`cssMin`

CSSの圧縮

初期値：false　※CSSを圧縮する。  
参考文献：https://github.com/cssnano/cssnano


`cssSortPropaty`

プロパティの並び替え

初期値：true ※プロパティを並び替える。  
参考文献：https://github.com/Siilwyn/css-declaration-sorter

`cssMergeMediaQuery`

MediaQueryをまとめる

初期値：true ※mediaqueryをマージする。  
参考文献：https://github.com/SassNinja/postcss-combine-media-query
