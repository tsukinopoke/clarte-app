# Clarté（クラルテ）

暮らしに必要なことを、美しく整える。
自分と家族の期限・手続きを、ひとつに。

運転免許証・パスポート・車検・保険・マイナンバーカード（カード本体と電子証明書）などの期限をまとめて、近づいたら知らせる無料のWebアプリです。

- 免許証番号などの番号は入れない作りです
- ログインしないときは、データはこの端末だけに保存されます
- Googleでログインすると、自分のGoogleドライブに保存し、Googleカレンダーに通知付きで登録できます

## 公開のしかた（GitHub Pages）

1. GitHubで新しいリポジトリ `clarte-app` を作る（Public）
2. このフォルダのファイルを全部、フォルダに分けずにそのままアップロード
3. Settings → Pages → Branch を `main` / `/(root)` にして Save
4. 数分後に `https://tsukinopoke.github.io/clarte-app/` で開けます

リポジトリ名を変えたときは、index.html の `og:url`・`og:image`・`APP_URL` と info.json の `url` も同じ名前に直してください。

## Googleログインを使えるようにする

ここまでしなくても、ログインなしで全部の機能が使えます（カレンダーは「1つずつ追加」とiPhone用ファイルになります）。

1. [Google Cloud Console](https://console.cloud.google.com/) を開く（My100と同じプロジェクトを使ってもOK）
2. 「APIとサービス」→「ライブラリ」で **Google Drive API** と **Google Calendar API** を有効にする
3. 「OAuth 同意画面（Google Auth Platform）」で
   - アプリ名：Clarté
   - ホームページ：`https://tsukinopoke.github.io/clarte-app/`
   - プライバシーポリシー：`https://tsukinopoke.github.io/clarte-app/privacy.html`
   - 利用規約：`https://tsukinopoke.github.io/clarte-app/terms.html`
   - 「データアクセス」に次の2つを追加
     - `https://www.googleapis.com/auth/drive.file`
     - `https://www.googleapis.com/auth/calendar.app.created`
4. 「クライアント」→「クライアントを作成」→ 種類は **ウェブ アプリケーション**
   - 承認済みの JavaScript 生成元：`https://tsukinopoke.github.io`
5. できた「クライアントID」（`〜.apps.googleusercontent.com`）を、index.html の上のほうの `GOOGLE_CLIENT_ID: ''` の `''` の中に貼る
6. 公開前のあいだは「対象」→「テストユーザー」に、使う人のGmailを追加しておく

### いまの設定（2026年12月）

- クライアントIDは入れてあります。ログインとドライブ保存は使えます。
- カレンダーにまとめて登録する機能は `CALENDAR_API: false` で止めています。Googleの審査が通ったら、index.html の `CALENDAR_API` を `true` にして、データアクセスに calendar.app.created を戻してください。

### Googleの審査について

- カレンダーの許可は、Googleの審査（確認）が必要な種類です。審査が通るまでは、テストユーザーに入れた人だけがログインできます。
- 審査では、アプリの動きとログインの流れを見せる動画などを出します。
- ドライブ（drive.file）は、このアプリが作ったファイルだけを使う許可です。

## ファイル一覧（全部 index.html と同じ場所に置く）

| ファイル | 中身 |
| --- | --- |
| index.html | アプリ本体（1つで完結） |
| privacy.html | プライバシーポリシー（Googleの審査で使う） |
| terms.html | 利用規約・免責事項 |
| manifest.webmanifest | ホーム画面に追加したときの設定 |
| favicon-32.png | ブラウザのタブ（32×32） |
| apple-touch-icon.png | iPhoneのホーム画面（180×180） |
| icon-192.png / icon-512.png | Androidのホーム画面・アプリとして追加したとき |
| icon-maskable-512.png | Androidの丸いアイコン（絵を中央に小さめ） |
| icon-1024.png | アイコンの元の大きさ |
| ogp.png | XやLINEでURLを送ったときの画像（1200×630） |
| card.png | TSUKINO LAB 用の説明画像（1080×1350） |
| screen-1〜3.png | 画面の例（ホーム／くわしく見る／候補から選ぶ）。データはすべて例です |
| info.json | TSUKINO LAB 掲載用の情報 |

## データの形（あとで作り変えるとき用）

```
{ v:1,
  people:[{id, name, color, updatedAt}],
  items:[{id, personId, preset, title, due, cycle(か月), from('due'|'done'),
          notify:[何日前…], place, bring, url, memo, history:[…], cal, ended, updatedAt}],
  meta:{calendarId} }
```

消したものは `{id, deleted:true, updatedAt}` として残し、端末とドライブのデータを合わせるときに「新しいほう」を使います。保存まわりは index.html の `Cloud` にまとめてあります。
