# 08. WordPress Setup

## 目的

WordPressをWebサーバーに導入し、Apache・PHP・MySQLと連携してWebサイトを構築する。

また、MySQLで作成したデータベースとWordPressを接続し、管理画面から記事を投稿して、Webブラウザに表示できる環境を構築する。

## 作業内容

- WordPress日本語版のダウンロード
- MacからLinuxへのファイル転送
- unzipコマンドによるファイルの展開
- WordPressファイルの配置
- MySQLデータベースの作成
- WordPress用MySQLユーザーの作成
- データベースへのアクセス権限の付与
- wp-config.phpの作成と設定
- WordPressの初期セットアップ
- 管理画面へのアクセス確認
- トップページの表示確認
- 記事の投稿と表示確認

## 確認・調査した内容

### 1. WordPress日本語版のダウンロード

WordPress公式サイトから、日本語版のZIPファイルをダウンロードした。

#### ダウンロードしたファイル

- `wordpress-7.1.5-ja.zip`

#### Linuxへのファイル転送

Macのターミナルからscpを使用して、ダウンロードしたZIPファイルをLinuxに転送した。

実行したコマンド：

```bash
scp ~/Downloads/wordpress-7.1.5-ja.zip linuxuser@192.168.64.3:/home/linuxuser/
```

転送後、Linux側でファイルが存在することを確認した。

### 2. WordPressファイルの展開

Linux上でZIPファイルを展開するため、unzipコマンドを使用した。

最初に実行したコマンド：

```bash
unzip ~/wordpress-7.1.5-ja.zip
```

#### 発生した問題：unzipコマンドが見つからない

実行時に `unzip: command not found` が発生した。

原因は、Linux環境にunzipがインストールされていなかったことだった。

#### 対応：unzipのインストール

パッケージ管理ツールのDNFを使用してunzipをインストールした。

実行したコマンド：

```bash
sudo dnf install unzip
```

インストール後、再度ZIPファイルを展開した。

```bash
unzip ~/wordpress-7.1.5-ja.zip
```

実行結果：

- WordPressのファイルが展開された。
- `wordpress` ディレクトリが作成された。

### 3. WordPressファイルの配置

展開したWordPressのファイルを、Webサーバーの公開ディレクトリに配置した。

配置先：

- `/var/www/yuto/blog/`

WordPressのファイルをWebサーバーから参照できる場所に配置することで、ブラウザからアクセスできるようにする。

### 4. MySQLデータベースの作成

WordPressのデータを保存するため、MySQLに専用のデータベースを作成した。

データベース名：

- `wordpress`

実行したSQL：

```sql
CREATE DATABASE wordpress;
```

実行結果：

- データベースの作成が完了した。

### 5. WordPress用MySQLユーザーの作成

WordPressからMySQLに接続するため、専用ユーザーを作成した。

作成したユーザー：

- ユーザー名：`wpuser`
- ホスト：`localhost`

実行したSQL：

```sql
CREATE USER 'wpuser'@'localhost'
IDENTIFIED BY '設定したパスワード';
```

#### 発生した問題：SQLの構文エラー

最初の実行では `ERROR 1064` が発生した。

SQLの構文に問題があったため、記述を修正して再実行した。

#### 発生した問題：パスワードポリシー違反

続けて `ERROR 1819` が発生した。

原因は、設定したパスワードがMySQLのパスワードポリシーを満たしていなかったことだった。

パスワードを条件に合う強度のものに変更して再実行した。

実行結果：

- `wpuser` の作成が完了した。

※実際に設定したパスワードはセキュリティ上の理由から記載していない。

### 6. データベースへのアクセス権限の付与

WordPress用ユーザーが `wordpress` データベースを操作できるように権限を付与した。

実行したSQL：

```sql
GRANT ALL PRIVILEGES ON wordpress.*
TO 'wpuser'@'localhost';
```

続けて権限情報を反映した。

```sql
FLUSH PRIVILEGES;
```

設定内容：

- 対象データベース：`wordpress`
- 対象ユーザー：`wpuser@localhost`
- 付与した権限：`ALL PRIVILEGES`

これにより、WordPressが専用ユーザーを使用してデータベースを操作できるようにした。

### 7. wp-config.phpの作成

WordPressからMySQLに接続するため、設定ファイルである `wp-config.php` を作成した。

最初にWordPressに用意されているサンプル設定ファイルをコピーした。

実行したコマンド：

```bash
sudo cp -v /var/www/yuto/blog/wp-config-sample.php /var/www/yuto/blog/wp-config.php
```

作成したファイル：

- `/var/www/yuto/blog/wp-config.php`

このファイルには、WordPressのデータベース接続情報などを設定する。

#### データベース接続設定

設定する内容：

| 項目 | 設定値 |
|---|---|
| データベース名 | wordpress |
| ユーザー名 | wpuser |
| パスワード | 設定したパスワード |
| ホスト名 | localhost |

`wp-config.php` のデータベース設定部分を編集した。

```php
define( 'DB_NAME', 'wordpress' );

define( 'DB_USER', 'wpuser' );

define( 'DB_PASSWORD', '設定したパスワード' );

define( 'DB_HOST', 'localhost' );
```

これらの設定によって、WordPressが接続先のMySQLデータベースを認識できるようになる。

※実際のパスワードは記載していない。

### 8. WordPressの初期セットアップ

設定ファイルの作成後、WebブラウザからWordPressにアクセスした。

WordPressの初期セットアップ画面が表示されたため、画面の案内に従って初期設定を行った。

初期セットアップでは、サイトの基本情報や管理者アカウントなどを設定した。

実行結果：

- WordPressの初期セットアップが完了した。
- 管理画面にアクセスできる状態になった。

### 9. WordPress管理画面へのアクセス確認

初期セットアップ完了後、WordPressの管理画面にアクセスした。

管理画面では、投稿の作成や編集、サイトの設定などを行うことができる。

確認結果：

- 管理画面が正常に表示された。
- 管理者アカウントでログインできることを確認した。

### 10. WordPressトップページの表示確認

WordPressのトップページにアクセスし、サイトが正常に表示されることを確認した。

確認結果：

- WordPressのトップページが表示された。
- Apache・PHP・MySQLとWordPressが連携して動作していることを確認した。

### 11. 記事の投稿と表示確認

WordPressの管理画面から記事を投稿し、トップページに表示されることを確認した。

#### Hello world! の確認

WordPressの初期状態で用意されているサンプル投稿 `Hello world!` が表示されることを確認した。

#### テスト投稿

管理画面からテスト用の記事を作成して投稿した。

確認結果：

- 管理画面から記事を投稿できた。
- 投稿した記事がWebブラウザ上に表示された。
- WordPressからMySQLへのデータ保存と、保存したデータの表示が正常に動作することを確認した。

## 学んだこと

- WordPressはPHPで動作するCMS（コンテンツ管理システム）であり、MySQLを使用して記事やユーザーなどの情報を管理することを学んだ。
- WordPressを動作させるには、Apache・PHP・MySQLとの連携が必要になることを学んだ。
- WordPress専用のデータベースユーザーを作成し、必要なデータベースに権限を付与することで接続できることを学んだ。
- `wp-config.php` はWordPressの重要な設定ファイルであり、データベースの接続情報などを管理していることを学んだ。
- unzipなどのLinuxコマンドは、必要に応じてパッケージをインストールすることで使用できることを学んだ。
- WordPressの管理画面から記事を作成・投稿でき、投稿したデータがMySQLに保存されることを学んだ。
- Webサイトは、Webサーバー・プログラム・データベースが連携することで動作していることを理解した。

## 参考資料

### 1. WordPress公式資料

- WordPress日本語公式サイト  
  https://ja.wordpress.org/

- WordPressダウンロード  
  https://ja.wordpress.org/download/

- WordPress公式ドキュメント  
  https://wordpress.org/documentation/

- WordPressのインストール  
  https://developer.wordpress.org/advanced-administration/before-install/howto-install/

- wp-config.phpの編集  
  https://developer.wordpress.org/advanced-administration/wordpress/wp-config/

### 2. MySQL公式資料

- CREATE DATABASE  
  https://dev.mysql.com/doc/refman/8.4/en/create-database.html

- CREATE USER  
  https://dev.mysql.com/doc/refman/8.4/en/create-user.html

- GRANT  
  https://dev.mysql.com/doc/refman/8.4/en/grant.html

### 3. PHP公式資料

- PHP公式マニュアル  
  https://www.php.net/manual/ja/

### 4. AlmaLinux公式資料

- AlmaLinux公式サイト  
  https://almalinux.org/
