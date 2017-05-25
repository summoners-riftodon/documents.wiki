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

