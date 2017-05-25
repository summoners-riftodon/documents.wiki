# Let's Encrypt

summoners-riftodon.jp は Let's Encrypt を使って証明書を取得しています。

コマンドなどは基本的にrootで実行してください。

## 証明書の一覧表示と期限確認

rootユーザーで以下を実行

```
certbot-auto certificates
```

## 証明書の更新

期限が近い場合に更新

```
certbot-auto renew
```

期限にかかわらず強制的に証明書を更新（Let's Encrypt側で取得制限があるので注意）

```
certbot-auto renew --force-renewal
```

## 証明書の自動更新

以下をcronに登録してあります。

```
0 7 * * 2 /usr/bin/certbot-auto certificates >> /root/log/certbot.log 2>&1 && service nginx stop && /usr/bin/certbot-auto renew --force-renewal >> /root/log/certbot.log 2>&1 && service nginx start
```

- 火曜日朝7時に自動更新（ダウンタイム数秒ほど）
- certbot-auto 実行時に稀に certbot の更新が挟まったりする。nginx stop してから更新が始まったりするとダウンタイムが長くなるので、certbot-auto certificates で証明書一覧の出力兼更新確認などをしてから、nginx stop → 証明書更新 → nginx start を行う
- ログは /root/log/certbot.log で見られる。証明書が更新できているかどうか、証明書の期限とかがわかるはず。
- ログローテーションとかはしてない

## 参考

- [さくらの VPS + CentOS7 で 俺専用 Mastodon インスタンスを立ててみた話](https://hyper-text.org/archives/2017/04/mastodon-instance-single-user.shtml)
  - これは Cent OS
- [Let's Encrypt サーバー証明書の取得と自動更新設定メモ](https://blog.apar.jp/linux/3619/)
- [Let's Encrypt の使い方](https://letsencrypt.jp/usage/)