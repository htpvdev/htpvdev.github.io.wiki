# PHP に関係する学習事項まとめ



# Laravel

Laravelとは、PHPで作成されたWebアプリケーションのフレームワークであり、Webアプリに必要な機能を構築してくれていたり、開発用の便利なツールが搭載されている。
Symfonyという同様のPHPフレームワークを基盤に作成されているらしい。

## Artisanコマンド

Laravelのアプリケーションのディレクトリには、artisanというファイルがあり、これをphpコマンドで実行することで、
様々な開発用の機能が利用できる。

### キャッシュクリアコマンド

- アプリキャッシュのクリア
  - `php artisan cache:clear`

- viewキャッシュのクリア
  - `php artisan view:clear`

- configキャッシュのクリア
  - `php artisan config:clear`

- routeキャッシュのクリア
  - `php artisan route:clear`

### キャッシュ生成コマンド

上記のキャッシュクリアコマンドと似ているが、以下のコマンドはキャッシュをクリアして、最新のキャッシュを作るコマンド。
なので、アプリ内キャッシュが頻繁に更新されるであろうローカル開発環境などでは、使わない方がよい。
逆に、本番サーバー環境では、処理速度向上・負荷軽減のためにキャッシュを生成した方がよい。

- viewキャッシュのクリア・生成
  - `php artisan view:cache`

- configキャッシュのクリア・生成
  - `php artisan config:cache`

- routeキャッシュのクリア・生成
  - `php artisan route:cache`


### storage/ リンクの作成

動的に生成されるファイル(画像アップロードやCSV作成機能など)は本来storage/ディレクトリにて管理する。
なので、ファイルを静的URLのパスでアクセスしたいとき(アップロードした画像の閲覧など)、
publicディレクトリに直接ファイルを置く方法はあまりよくない。  
それよりも、publicディレクトリには、storageディレクトリへのシンボリックリンクを作成した方がよい。
以下のコマンドで、シンボリックリンクが作成される。
(publicディレクトリにstorageという名前のバイナリファイルが作られる)
シンボリックリンクを作成すると、storage/内のファイルを公開する事ができるようになる。

`php artisan storage:link`

### 補足...エラー対応コマンド

`chmod 707 -R storage`

<br>

localhostにアクセスすると、以下のエラーページが表示されることがある。

```
UnexpectedValueException
The stream or file "/work/src/storage/logs/laravel.log" could not be opened in append mode: Failed to open stream: Permission denied
http://localhost/
```

このエラーは、phpを実行するアプリケーション(今回の場合はnginxサーバ)に、storage/内のファイルの書き込み権限がないことで、storage/内にlogを記録できないことで発生するもの。

<br>

これを解決するには、このコマンドを実行する。  
このコマンドで、nginxアプリケーションに対してstorage/以下のファイルの全権限を与えることができる。

<br>

### `php artisan key:generate`

<br>

encryption key の生成。  
artisan コマンドで encryption key を設定する。  
(参考：https://qiita.com/ponsuke0531/items/197c76fcb9300d7c5f36)。

<br>

### `php artisan migrate:fresh --seed`

<br>

DBの構築とテストデータの作成  
