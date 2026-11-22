# 07. MySQL Setup

## 目的

MySQL 8系をインストールし、データベースとテーブルを作成する。

また、PHPからMySQLに接続して、登録した自分の名前をWebブラウザに表示できる環境を構築する。

## 作業内容

- MySQL公式リポジトリの導入
- MySQL 8.4 LTSの設定
- MySQL Community Serverのインストール
- MySQLの自動起動と起動確認
- rootユーザーのパスワード設定
- データベースとテーブルの作成
- データの登録と抽出
- PHPのMySQL接続機能の追加
- PHPからMySQLへの接続確認
- Webブラウザでの表示確認

## 確認・調査した内容

### 1. MySQL公式リポジトリの導入

MySQL公式サイトから、AlmaLinux 10に対応するリポジトリのRPMファイルをダウンロードした。

#### ダウンロードしたファイル

- `mysql84-community-release-el10-3.noarch.rpm`

#### Linuxへの転送

Macのターミナルからscpを使ってLinuxに転送した。

実行したコマンド：

- `scp ~/Downloads/mysql84-community-release-el10-3.noarch.rpm linuxuser@192.168.64.3:/home/linuxuser/`

転送後、Linux側でファイルがあることを確認した。

実行したコマンド：

- `ls -lh ~/mysql84-community-release-el10-3.noarch.rpm`

#### リポジトリのインストール

実行したコマンド：

- `sudo dnf install ./mysql84-community-release-el10-3.noarch.rpm`

実行結果：

- MySQL公式リポジトリの設定パッケージをインストールした。

※公式マニュアルではYumを使った手順が紹介されているが、今回はAlmaLinux 10のDNFを使用した。

### 2. MySQLリポジトリの設定

最初に有効になっているMySQLのリポジトリを確認した。

実行したコマンド：

- `dnf repolist enabled | grep mysql`
- `dnf repolist all | grep mysql`

確認結果：

- 最初はMySQL 9.7 LTSのリポジトリが有効だった。
- MySQL 8.4 LTSのリポジトリは無効だった。

課題ではMySQL 8系が指定されているため、8.4 LTSを使うように変更した。

#### 9.7 LTSの無効化

実行したコマンド：

- `sudo dnf config-manager --disable mysql-9.7-lts-community`
- `sudo dnf config-manager --disable mysql-tools-9.7-lts-community`

#### 8.4 LTSの有効化

実行したコマンド：

- `sudo dnf config-manager --enable mysql-8.4-lts-community`
- `sudo dnf config-manager --enable mysql-tools-8.4-lts-community`

#### 設定後の確認

実行したコマンド：

- `dnf repolist enabled | grep mysql`

確認結果：

- `mysql-8.4-lts-community`
- `mysql-connectors-community`
- `mysql-tools-8.4-lts-community`

上記のリポジトリが有効になっていることを確認した。

### 3. MySQLのインストール

MySQL Community Serverをインストールした。

最初に実行したコマンド：

- `sudo dnf install mysql-community-server`

#### 発生した問題：パッケージの競合

インストール時に、MySQL公式パッケージとAlmaLinux標準リポジトリのパッケージが競合した。

主な競合ファイル：

- `/usr/bin/mysql`
- `/usr/sbin/mysqld`
- `mysqld.service`

#### 原因と対応

AlmaLinux側のMySQL 8.4パッケージが弱い依存関係として追加され、MySQL公式パッケージと競合していた。

インストール状況を確認した。

実行したコマンド：

- `rpm -qa | grep -E '^(mysql|mariadb)'`
- `dnf list installed 'mysql*'`

確認結果：

- MySQLのリポジトリ設定パッケージ以外はインストールされていなかった。

そこで、弱い依存関係を自動インストールしない設定を追加して、再度インストールした。

実行したコマンド：

- `sudo dnf install mysql-community-server --setopt=install_weak_deps=False`

実行結果：

- パッケージの競合が解消され、インストールが完了した。
- MySQL Community Server 8.4.13がインストールされた。
- アーキテクチャはaarch64だった。

※このオプションは今回の環境で発生した競合への対応として使用した。MySQL公式マニュアルの基本コマンドに追加した環境依存の設定である。

### 4. MySQLの起動と自動起動の確認

#### 自動起動の確認

実行したコマンド：

- `systemctl is-enabled mysqld`

実行結果：

- `enabled` と表示された。
- 自動起動が有効になっていることを確認した。

#### MySQLの起動

実行したコマンド：

- `sudo systemctl start mysqld`

#### 起動状態の確認

実行したコマンド：

- `sudo systemctl status mysqld`

実行結果：

- `active (running)` と表示された。
- MySQLが正常に起動していることを確認した。

### 5. rootユーザーのパスワード設定

MySQLの初期パスワードをログから確認した。

実行したコマンド：

- `sudo grep 'temporary password' /var/log/mysqld.log`

確認後、MySQLにログインした。

実行したコマンド：

- `mysql -u root -p`

ログイン後、rootユーザーのパスワードを変更した。

実行したSQL：

```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY '設定したパスワード';
```

最初はパスワードの条件を満たしていなかったため、変更に失敗した。

パスワードを修正して再実行し、正常に変更できた。

※パスワードはセキュリティ上の理由から記載していない。

### 6. データベースの作成

課題で指定されている `hbtask` データベースを作成した。

実行したSQL：

```sql
CREATE DATABASE hbtask;
```

実行結果：

- `Query OK` と表示された。

続けて、使用するデータベースを選択した。

```sql
USE hbtask;
```

実行結果：

- `Database changed` と表示された。

### 7. meiboテーブルの作成

`hbtask` データベース内に、課題で指定されている `meibo` テーブルを作成した。

#### カラム

| カラム名 | データ型 |
|---|---|
| number | INT |
| username | VARCHAR |

実行したSQL：

```sql
CREATE TABLE meibo (
    number INT,
    username VARCHAR(255)
);
```

実行結果：

- テーブルの作成が完了した。

※VARCHARには文字数の指定が必要なため、今回は255を指定した。

### 8. データの登録

課題で指定されているデータを登録した。

| number | username |
|---|---|
| 1 | YUTO INOUE |

実行したSQL：

```sql
INSERT INTO meibo (number, username)
VALUES (1, 'YUTO INOUE');
```

#### 発生した問題：SQLの構文エラー

最初の実行では `ERROR 1064 (42000)` が発生した。

原因は、文字列を囲む引用符にスマートクォートを使っていたことだった。

半角のシングルクォートに修正して再実行した。

実行結果：

- `Query OK, 1 row affected` と表示された。
- データの登録が完了した。

### 9. 登録データの確認と抽出

登録したデータを確認した。

実行したSQL：

```sql
SELECT * FROM meibo;
```

実行結果：

- `number` が1
- `username` がYUTO INOUE

登録したデータが表示された。

続けて、課題で指定されているnumberが1のデータだけを抽出した。

実行したSQL：

```sql
SELECT * FROM meibo WHERE number = 1;
```

実行結果：

- `number = 1` のレコードが1件表示された。
- `1 row in set` と表示された。

### 10. PHPのMySQL接続機能の追加

PHPからMySQLに接続するため、mysqliが有効になっているか確認した。

最初に実行したコマンド：

- `php -m | grep -i mysqli`

実行結果：

- 何も表示されなかった。
- mysqliが有効になっていないことを確認した。

#### php-mysqlndの確認

実行したコマンド：

- `sudo dnf info php-mysqlnd`

確認結果：

- バージョン：7.4.33
- リポジトリ：remi-modular
- アーキテクチャ：aarch64

現在のPHP 7.4.33に対応したパッケージがあることを確認した。

#### インストール

実行したコマンド：

- `sudo dnf install php-mysqlnd`

実行結果：

- php-mysqlndのインストールが完了した。

#### mysqliの確認

実行したコマンド：

- `php -m | grep -i mysqli`

実行結果：

- `mysqli` と表示された。
- コマンドライン版PHPで有効になっていることを確認した。

### 11. PHPファイルの作成

PHPからMySQLに接続し、登録した名前を取得するためのファイルを作成した。

作成したファイル：

- `/var/www/yuto/mysql.php`

実行したコマンド：

- `sudo vi /var/www/yuto/mysql.php`

#### PHPファイルの内容

```php
<?php
$mysqli = new mysqli("localhost", "root", "設定したrootパスワード", "hbtask");

if ($mysqli->connect_error) {
    die("接続失敗: " . $mysqli->connect_error);
}

$sql = "SELECT * FROM meibo WHERE number = 1";
$result = $mysqli->query($sql);

while ($row = $result->fetch_assoc()) {
    echo "私の名前は" . $row["username"] . "です。";
}

$mysqli->close();
?>
```

#### コードの内容

- `new mysqli()` でMySQLに接続する。
- `localhost` は接続先の指定。
- `hbtask` は使用するデータベース。
- `SELECT` でnumberが1のデータを取得する。
- `fetch_assoc()` で取得したデータを読み込む。
- `echo` で名前を表示する。
- `close()` で接続を終了する。

※実際のrootパスワードはPHPファイルに設定したが、ここには記載していない。

### 12. PHPの構文チェック

PHPファイルに文法上のエラーがないか確認した。

実行したコマンド：

- `php -l /var/www/yuto/mysql.php`

実行結果：

- `No syntax errors detected in /var/www/yuto/mysql.php`

PHPの構文に問題がないことを確認した。

### 13. ブラウザでの動作確認

作成したPHPファイルにSafariからアクセスした。

アクセスしたURL：

- `http://yuto-hbtask.local/mysql.php`

#### 最初の確認

ブラウザには何も表示されず、白い画面になった。

PHPの構文チェックでは問題がなかったため、Apacheのエラーログを確認した。

実行したコマンド：

- `sudo tail -n 30 /var/log/httpd/yuto_error.log`

確認されたエラー：

```text
PHP Fatal error: Uncaught Error: Class 'mysqli' not found
```

PHPファイルの2行目でmysqliクラスが見つからないエラーが発生していた。

#### 原因の調査

PHPが読み込んでいる設定ファイルを確認した。

実行したコマンド：

- `php --ini`

確認結果：

- 設定ファイル：`/etc/php.ini`
- 追加設定ディレクトリ：`/etc/php.d`
- `30-mysqli.ini`
- `30-pdo_mysql.ini`

コマンドライン版PHPではmysqliの設定ファイルが読み込まれていた。

一方、Apache経由ではmysqliが見つからない状態だった。

#### 対応：Apacheの再起動

PHP拡張機能の追加後、Apache側でも読み込み直しが必要と考え、Apacheを再起動した。

実行したコマンド：

- `sudo systemctl restart httpd`

#### 再確認

再度Safariで以下のURLにアクセスした。

- `http://yuto-hbtask.local/mysql.php`

表示結果：

```text
私の名前はYUTO INOUEです。
```

MySQLからデータを取得して、ブラウザに表示できることを確認した。

---

## 学んだこと

- MySQLではSQLを使ってデータベースやテーブルを作成し、データの登録や検索ができることを学んだ。
- `WHERE` を使うことで、条件に合うデータだけを取り出せることを学んだ。
- PHPからMySQLに接続するには、mysqliなどの接続機能が必要になることを学んだ。
- PHPの構文チェックで問題がなくても、実際にブラウザから実行するとエラーが発生する場合があることを学んだ。
- Apacheのエラーログを見ることで、ブラウザに表示されない原因を調べられることを学んだ。
- コマンドライン版PHPとApache経由のPHPでは、動作する環境が異なる場合があることを学んだ。

## 参考資料

### 1. MySQL公式資料

- MySQL Yum Repositoryを使用したインストール
  https://dev.mysql.com/doc/refman/8.4/en/linux-installation-yum-repo.html

- MySQL公式リポジトリ
  https://dev.mysql.com/downloads/repo/yum/

- CREATE DATABASE
  https://dev.mysql.com/doc/refman/8.4/en/create-database.html

- CREATE TABLE
  https://dev.mysql.com/doc/refman/8.4/en/create-table.html

- INSERT
  https://dev.mysql.com/doc/refman/8.4/en/insert.html

- SELECT
  https://dev.mysql.com/doc/refman/8.4/en/select.html

### 2. PHP公式資料

- mysqli
  https://www.php.net/manual/ja/book.mysqli.php

- mysqliのインストール
  https://www.php.net/manual/ja/mysqli.installation.php

- MySQL Native Driver
  https://www.php.net/manual/ja/book.mysqlnd.php

### 3. Remi公式資料

- Remi Repository
  https://rpms.remirepo.net/
