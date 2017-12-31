### Web.config の `<appSettings>` の設定値について
Azure Web App の「アプリケーション設定」

- `app:RequireHttps`
  - HTTPS を強制する場合は `true`。既定値は `false`。
- `app:PermanentHttps`
  - HTTPS を永続化する場合は `true`。既定値は `false`。
  - HTTP ステータス コードは、`true` のとき 301、`false` のとき 302。
