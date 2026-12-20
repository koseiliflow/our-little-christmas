# Our Little Christmas

二人でつくる、25日間のクリスマス。

## 開発構成

- Frontend: HTML / CSS / JavaScript
- Authentication / Database / Storage: Supabase
- Hosting: Vercel または GitHub Pages

## Supabase

このHTMLには、Our Little Christmas専用SupabaseプロジェクトのURLとPublishable Keyを設定済みです。

- Project ID: `esotywqxnguiuqcfhjfi`
- Region: Tokyo (`ap-northeast-1`)

Publishable Keyはブラウザで使用する公開用キーです。SupabaseのSecret keyやService Role Keyは絶対にHTMLへ追加しないでください。

## 初回セットアップ

1. `index.html` を静的ホスティングへ配置します。
2. Supabase DashboardのAuthentication > URL Configurationで、公開先URLをSite URLおよびRedirect URLsに登録します。
3. Authentication > ProvidersでEmail認証を有効にします。
4. 二人それぞれがアカウントを登録します。
5. 最初のユーザーが共有スペースを作成し、表示された招待コードを相手へ共有します。
6. 二人目が招待コードで参加します。

## 注意

- 現在は静的HTMLのプロトタイプです。
- 本番公開前に、スマートフォン2台で新規登録、ログイン、招待、写真投稿、ミッション、手紙の開封制御をテストしてください。
- メール確認を有効にしている場合、確認メール内のリンクから認証を完了してください。
- 写真は非公開Storage bucketへ保存され、署名付きURLで表示します。
