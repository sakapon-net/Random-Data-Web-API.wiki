### Web.config の `<appSettings>` の設定値について
Azure Web App 上では「アプリケーション設定」。

- `app:RequireHttps`
  - HTTPS を強制する場合は `true`。既定値は `false`。
- `app:PermanentHttps`
  - HTTPS を永続化する場合は `true`。既定値は `false`。
  - HTTP ステータス コードは、`true` のとき 301、`false` のとき 302。

### 参照
- [Windows Azure Web サイトで SSL を強制する](https://sakapon.wordpress.com/2014/02/09/azurewebsites-ssl/)
- [静的コンテンツにも SSL を強制する](https://sakapon.wordpress.com/2014/04/18/static-contents-ssl/)
