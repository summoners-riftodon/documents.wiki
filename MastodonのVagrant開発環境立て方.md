## 概要

Mastodonのローカル開発環境をVagrantで立てる場合の手順

## バージョン

* Mastodon v 2.5.2 の時に書いた資料です。

## 手順

基本的には公式ドキュメントの手順に従います。

* https://github.com/tootsuite/documentation/blob/master/Running-Mastodon/Vagrant-guide.md

ただし、 `foreman start` して、 `http://localhost:3000/` でアクセスした場合に、webpackでエラーが出ることがある。

```
02:28:04 webpack.1 | ERROR in ./app/javascript/styles/application.scss
02:28:04 webpack.1 | Module build failed (from ./node_modules/mini-css-extract-plugin/dist/loader.js):
02:28:04 webpack.1 | ModuleBuildError: Module build failed (from ./node_modules/sass-loader/lib/loader.js):
02:28:04 webpack.1 | Error: Missing binding /vagrant/node_modules/node-sass/vendor/linux-x64-57/binding.node
02:28:04 webpack.1 | Node Sass could not find a binding for your current environment: Linux 64-bit with Node.js 8.x
02:28:04 webpack.1 |
02:28:04 webpack.1 | Found bindings for the following environments:
02:28:04 webpack.1 |   - Linux 64-bit with Node.js 6.x
02:28:04 webpack.1 |
02:28:04 webpack.1 | This usually happens because your environment has changed since running `npm install`.
02:28:04 webpack.1 | Run `npm rebuild node-sass` to download the binding for your current environment.
02:28:04 webpack.1 |     at module.exports (/vagrant/node_modules/node-sass/lib/binding.js:15:13)
02:28:04 webpack.1 |     at Object.<anonymous> (/vagrant/node_modules/node-sass/lib/index.js:14:35)
02:28:04 webpack.1 |     at Module._compile (module.js:653:30)
02:28:04 webpack.1 |     at Object.Module._extensions..js (module.js:664:10)
02:28:04 webpack.1 |     at Module.load (module.js:566:32)
02:28:04 webpack.1 |     at tryModuleLoad (module.js:506:12)
02:28:04 webpack.1 |     at Function.Module._load (module.js:498:3)
02:28:04 webpack.1 |     at Module.require (module.js:597:17)
02:28:04 webpack.1 |     at require (internal/module.js:11:18)
02:28:04 webpack.1 |     at Object.sassLoader (/vagrant/node_modules/sass-loader/lib/loader.js:24:22)
02:28:04 webpack.1 |     at runLoaders (/vagrant/node_modules/webpack/lib/NormalModule.js:284:20)
02:28:04 webpack.1 |     at /vagrant/node_modules/loader-runner/lib/LoaderRunner.js:364:11
02:28:04 webpack.1 |     at /vagrant/node_modules/loader-runner/lib/LoaderRunner.js:230:18
02:28:04 webpack.1 |     at runSyncOrAsync (/vagrant/node_modules/loader-runner/lib/LoaderRunner.js:143:3)
02:28:04 webpack.1 |     at iterateNormalLoaders (/vagrant/node_modules/loader-runner/lib/LoaderRunner.js:229:2)
02:28:04 webpack.1 |     at /vagrant/node_modules/loader-runner/lib/LoaderRunner.js:202:4
02:28:04 webpack.1 |     at process.nextTick (/vagrant/node_modules/enhanced-resolve/lib/CachedInputFileSystem.js:73:15)
02:28:04 webpack.1 |     at _combinedTickCallback (internal/process/next_tick.js:132:7)
02:28:04 webpack.1 |     at process._tickCallback (internal/process/next_tick.js:181:9)
02:28:04 webpack.1 |  @ multi (webpack)-dev-server/client?http://localhost:3035 ./app/javascript/styles/application.scss default[1]
```

Mastodonではnode 6系を要求しているけど、実際にインストールされているnodeが8系だというエラー。
nodeのバージョン管理のパッケージ「n」を入れてnode 6系を入れればエラーはなくなる。

```
sudo npm install -g n
sudo n 6.14.4
```

これでnodeが6系になるので、`foreman start` したら動く。

## PostgresQL

```
vagrant@mastodon:~$ psql --version
psql (PostgreSQL) 9.5.14

vagrant@mastodon:~$ psql -d mastodon_development
psql (9.5.14)
Type "help" for help.

postgres-# \l
                                       List of databases
         Name         |  Owner   | Encoding |   Collate   |    Ctype    |   Access privileges
----------------------+----------+----------+-------------+-------------+-----------------------
 mastodon_development | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 |
 mastodon_test        | vagrant  | UTF8     | en_US.UTF-8 | en_US.UTF-8 |
 postgres             | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 |
 template0            | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | =c/postgres          +
                      |          |          |             |             | postgres=CTc/postgres
 template1            | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | =c/postgres          +
                      |          |          |             |             | postgres=CTc/postgres
(5 rows)

mastodon_development=# \z
-- テーブル一覧が見られる

postgres-# \q
vagrant@mastodon:~$
```