# 09. LAMP環境の動作確認

## 1. 目的

これまで構築してきたLAMP環境が正常に動作しているか確認する。

Apache、PHP、MySQLがそれぞれ動作し、最終的にWordPressをブラウザから表示できることを確認する。

今回の確認では、各ソフトウェアのバージョンや起動状態、データベースの作成状況、PHPとMySQLの接続を確認する。

---

## 2. OS・システム情報の確認

### 目的

使用しているLinuxのOS情報とバージョンを確認する。

### 実行コマンド

```bash
cat /etc/os-release
uname -r
uname -m
```

### 実行結果

**OS情報**

```text
NAME="AlmaLinux"
VERSION="10.3 (Mauve Lion)"
RELEASE_TYPE="stable"
ID="almalinux"
ID_LIKE="rhel centos fedora"
VERSION_ID="10.3"
PLATFORM_ID="platform:el10"
PRETTY_NAME="AlmaLinux 10.3 (Mauve Lion)"
HOME_URL="https://almalinux.org/"
DOCUMENTATION_URL="https://wiki.almalinux.org/"
VENDOR_NAME="AlmaLinux"
VENDOR_URL="https://almalinux.org/"
BUG_REPORT_URL="https://bugs.almalinux.org/"
SUPPORT_END=2035-06-01
```

**カーネルバージョン**

```text
6.12.0-264.16.1.el10_3.aarch64
```

**CPUアーキテクチャ**

```text
aarch64
```

### 確認内容

- OSはAlmaLinux 10.3。
- CPUアーキテクチャはaarch64。

### 結果

使用しているOSとシステム情報を確認できた。

---

## 3. Apacheの動作確認

### 目的

Apacheが正常に起動していることを確認する。

### 実行コマンド

```bash
httpd -v
systemctl is-enabled httpd
sudo systemctl status httpd
```

### 実行結果

**Apacheのバージョン**

```text
Server version: Apache/2.4.63 (AlmaLinux)
Server built: Oct 14 2026 00:00:00
```

**自動起動設定**

```text
enabled
```

**サービスの状態**

```text
httpd.service - The Apache HTTP Server

Loaded: loaded (/usr/lib/systemd/system/httpd.service; enabled; preset: disabled)

Active: active (running)

Main PID: 771 (httpd)
```

### 確認内容

- Apacheのバージョンは2.4.63。
- サービスの状態がactive (running)となっている。
- enabledとなっており、OS起動時に自動起動する設定になっている。

### 結果

Apacheが正常に起動していることを確認できた。

---

## 4. PHPの動作確認

### 目的

PHPがインストールされ、正常に動作することを確認する。

### 実行コマンド

```bash
php -v
php -m | grep -Ei 'mysqli|pdo_mysql'
```

### 実行結果

**PHPのバージョン**

```text
PHP 7.4.33 (cli) (built: Nov 18 2026 11:03:13) ( NTS )

Zend Engine v3.4.0

with Zend OPcache v7.4.33
```

**MySQL接続用の拡張機能**

```text
mysqli
pdo_mysql
```

### 確認内容

- PHPのバージョンは7.4.33。
- MySQLに接続するためのmysqliとpdo_mysqlが読み込まれている。

### 結果

PHPがインストールされ、MySQLとの連携に必要な機能が利用できる状態であることを確認した。

---

## 5. MySQLの動作確認

### 目的

MySQLが正常に起動していることを確認する。

### 実行コマンド

```bash
mysql --version
systemctl is-enabled mysqld
sudo systemctl status mysqld
```

### 実行結果

**MySQLのバージョン**

```text
mysql Ver 8.4.13 for Linux on aarch64 (MySQL Community Server - GPL)
```

**自動起動設定**

```text
enabled
```

**サービスの状態**

```text
mysqld.service - MySQL Server

Loaded: loaded (/usr/lib/systemd/system/mysqld.service; enabled; preset: disabled)

Active: active (running)

Main PID: 944 (mysqld)

Status: "Server is operational"
```

### 確認内容

- MySQLのバージョンは8.4.13。
- サービスの状態がactive (running)となっている。
- enabledとなっており、OS起動時に自動起動する設定になっている。

### 結果

MySQLが正常に起動していることを確認できた。

---

## 6. データベース・テーブルの確認

### 目的

WordPress用のデータベースとテーブルが作成されていることを確認する。

### 実行コマンド

```bash
mysql -u wpuser -p -h localhost wordpress
```

MySQLにログイン後、以下のSQLを実行する。

```sql
SHOW DATABASES;
SHOW TABLES;
```

### 実行結果

**SHOW DATABASES;**

```text
+--------------------+
| Database           |
+--------------------+
| information_schema |
| performance_schema |
| wordpress          |
+--------------------+
3 rows in set (0.00 sec)
```

**SHOW TABLES;**

```text
+-----------------------+
| Tables_in_wordpress   |
+-----------------------+
| wp_commentmeta        |
| wp_comments           |
| wp_links              |
| wp_options            |
| wp_postmeta           |
| wp_posts              |
| wp_term_relationships |
| wp_term_taxonomy      |
| wp_termmeta           |
| wp_terms              |
| wp_usermeta           |
| wp_users              |
+-----------------------+
12 rows in set (0.00 sec)
```

### 確認内容

- wordpressというデータベースが存在する。
- wpuserでログインできる。
- WordPressで使用する12個のテーブルが作成されている。

### 結果

WordPress用のデータベースとテーブルが正常に作成されていることを確認できた。

---

## 7. PHPとMySQLの接続確認

### 目的

PHPからMySQLに接続できることを確認する。

### 確認方法

PHPの接続確認用ファイルを作成し、WordPressの設定ファイルに記載されているデータベース情報を利用して接続を確認した。

接続確認用のPHPコードはAIに相談しながら作成した。

### 確認に使用したPHPコード

```php
<?php

require_once __DIR__ . '/wp-config.php';

echo "PHP VERSION: " . PHP_VERSION . "<br>";

echo "SAPI: " . php_sapi_name() . "<br>";

$db = new mysqli(DB_HOST, DB_USER, DB_PASSWORD, DB_NAME);

if ($db->connect_error) {

    die("DB CONNECTION FAILED: " . $db->connect_error);

}

echo "DB CONNECTION SUCCESS!";

$db->close();

?>
```

### 確認URL

```text
http://yuto-hbtask.local/blog/db_test.php
```

### 実行結果

```text
PHP VERSION: 7.4.33
SAPI: apache2handler
DB CONNECTION SUCCESS!
```

### 確認内容

- ブラウザからPHPが実行されることを確認。
- PHPからMySQLへの接続に成功したことを確認。

### 結果

PHPとMySQLが連携して正常に動作することを確認できた。

---

## 8. WordPressの設定・ファイル確認

### 目的

WordPressのファイルが正しい場所に配置され、設定ファイルが存在することを確認する。

### 実行コマンド

```bash
ls -ld /var/www/yuto/blog/
ls -l /var/www/yuto/blog/wp-config.php
sudo grep -E "DB_NAME|DB_USER|DB_HOST" /var/www/yuto/blog/wp-config.php
```

### 実行結果

**WordPressのディレクトリ**

```text
drwxrwxr-x 5 linuxuser linuxuser 4096 Nov 24 05:47 /var/www/yuto/blog/
```

**設定ファイル**

```text
-rw-r--r-- 1 linuxuser linuxuser 3320 Nov 24 05:47 /var/www/yuto/blog/wp-config.php
```

**データベース接続設定**

```php
define( 'DB_NAME', 'wordpress' );
define( 'DB_USER', 'wpuser' );
define( 'DB_HOST', 'localhost' );
```

※DB_PASSWORDの値はセキュリティ上、記録には掲載しない。

### 確認内容

- WordPressの配置先は`/var/www/yuto/blog/`。
- `wp-config.php`が存在する。
- データベース名はwordpress。
- データベースユーザーはwpuser。

### 結果

WordPressのファイル配置と設定ファイルを確認できた。

---

## 9. WordPressのブラウザ表示確認

### 目的

構築したLAMP環境上でWordPressが正常に表示されることを確認する。

### 確認URL

```text
http://yuto-hbtask.local/blog/
```

### 確認内容

- ブラウザからWordPressにアクセスできること。
- WordPressのページが表示されること。
- 投稿した記事が表示されること。

### 結果

ブラウザからWordPressにアクセスし、ページが正常に表示されることを確認した。

---

## 10. 最終確認

今回の作業を通して、以下の項目を確認した。

| 確認項目 | 結果 |
|---|---|
| AlmaLinux | 確認済み |
| Apacheの起動 | 正常 |
| PHPの動作 | 正常 |
| MySQLの起動 | 正常 |
| データベースの作成 | 確認済み |
| テーブルの作成 | 12個確認 |
| PHPとMySQLの接続 | 成功 |
| WordPressのブラウザ表示 | 成功 |

### 総合結果

Apache、PHP、MySQLが正常に動作し、それぞれが連携していることを確認した。

また、PHPからMySQLへの接続にも成功し、最終的にブラウザからWordPressを表示できた。

以上より、今回構築したLAMP環境が正常に動作していることを確認できた。