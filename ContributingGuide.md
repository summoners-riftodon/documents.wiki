# summoners-riftodon.jp にプルリクエストを出したい

* 誰でも出していただいて構いません。
* @y0t4 @yoshikyoto で確認の上、問題なければマージ・デプロイいたします。

# 手順

* https://github.com/summoners-riftodon/mastodon の右上にある Fork ボタンを押してリポジトリを Fork します。
* Fork したリポジトリを clone して編集したり、 GitHub 上で編集します。
  * リフトドンのマスターブランチは `summoners-riftodon` ブランチとなていますので、このブランチから作業してください。
* プルリクエストを出します。
  * プルリクエスト作成時は、 base を `summoners-riftodon/mastodon` の `summoners-riftodon` にしてください。
  * 間違えて mastodon 本家に出したりすると恥ずかしくてティーモになって隠れたくなるので気をつけましょう。
* yota（ @y0t4 ）または utakata（ @yoshikyoto ）によってマージされてデプロイされるのを待ちます。

# 修正をする際の注意

本家mastodonの変更に追従しやすくするように、既存のコードへの修正はなるべく小さくしてください。よろしくお願いします。

例: https://github.com/summoners-riftodon/mastodon/pull/13

* この場合、 `app/javascript/mastodon/features/compose/components/announcements.js` に差分を押し込めることにより、 `app/javascript/mastodon/features/compose/index.js` に変更の影響が出ないようにしています。
* `app/javascript/mastodon/features/compose/index.js` はmastodon本家のアップデートによって変更される場合があるためです。

# 絵文字を追加・更新などしたい場合

* `app/javascript/mastodon/features/emoji/emoji.js` の `lolJson` が絵文字のデータです。ここを参考に追加・更新などしてください。

# 動作確認方法について

* 動作確認については、masotodon 本家のドキュメントを参考にしてください。
  * https://github.com/tootsuite/mastodon
* 現在 summoners-riftodon で動いている mastodon のバージョンは `v2.5.2` です。
  * `summoners-riftodon/mastodon` の releases のバージョンを確認してください。
  * https://github.com/summoners-riftodon/mastodon/releases
  * `sr<本家のバージョン>-<数字>` というリリースタグがついています。