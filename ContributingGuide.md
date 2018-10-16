# summoners-riftodon.jp にプルリクエストを出したい

* 誰でも出していただいて構いません。
* @y0t4 @yoshikyoto で確認の上、問題なければマージ・デプロイいたします。

# 修正をする際の注意

* 本家mastodonの変更に追従しやすくするように、既存のコードへの修正は小さくするとよいでしょう。

例: https://github.com/summoners-riftodon/mastodon/pull/13

* この場合、 `app/javascript/mastodon/features/compose/components/announcements.js` という、本家mastodonと関連のないファイルに可能な限り差分を入れるようにしていて、 `app/javascript/mastodon/features/compose/index.js` にはあまり変更の影響が出ないようにしています。
* `app/javascript/mastodon/features/compose/index.js` はmastodonのアップデートによって変更される場合があるためです。

# 絵文字を追加・更新などしたい場合

* `app/javascript/mastodon/features/emoji/emoji.js` の `lolJson` が絵文字のデータです。ここを参考に追加・更新などしてください。