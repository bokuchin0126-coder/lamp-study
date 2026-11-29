# 10a. Zabbix構築の試行と構成変更

## 1. 目的

既存のLAMP環境にZabbixを導入し、サーバー監視環境を構築することを試みた。

当初は、WordPressが動作している既存サーバーにZabbix Serverを追加する構成を想定していた。

既存のWordPressではPHP 7.4を使用していたため、Remiリポジトリのパッケージを利用してPHP 8.4を追加し、両方のPHPバージョンを共存させる方針とした。

しかし、課題の要件を再確認したところ、LAMP環境とは別に監視用サーバーを用意する必要があることが判明した。

そのため、既存サーバーへのZabbix構築を中止し、導入したパッケージやデータベースなどを整理・削除する方針に変更した。

今回は、構築を試みた内容と、構成変更に伴うロールバック作業について記録する。

---

## 2. 当初想定していた構成

### 目的

既存のWordPress環境に影響を与えず、同一サーバー上でZabbixを動作させることを想定した。

WordPressではPHP 7.4を使用しているため、Zabbix用にPHP 8.4を追加する方針とした。

### 当初の構成

| 用途 | ソフトウェア・バージョン |
|---|---|
| OS | AlmaLinux 10.3 |
| Webサーバー | Apache 2.4.63 |
| WordPress用PHP | PHP 7.4.33 |
| Zabbix用PHP | PHP 8.4.28 |
| データベース | MySQL 8.4.13 |
| 監視ソフトウェア | Zabbix 7.0 |

### 構成イメージ

```text
既存LAMPサーバー
├── Apache
├── PHP 7.4
│   └── WordPress
├── PHP 8.4
│   └── Zabbix用
├── MySQL 8.4
└── Zabbix Server 7.0
```

この構成では、PHPのバージョンごとに処理を分離する必要があるため、PHP-FPMやApacheの設定を利用することを想定した。

---

## 3. Remiリポジトリを利用したPHP 8.4の導入

### 目的

既存のWordPressで使用しているPHP 7.4を維持したまま、Zabbix用のPHP 8.4を追加する。

### 導入したパッケージ

- `php84-php-cli`
- `php84-php-fpm`
- `php84-php-mysqlnd`
- `php84-php-bcmath`
- `php84-php-gd`
- `php84-php-mbstring`
- `php84-php-xml`
- `php84-php-opcache`

### 実施内容

Remiリポジトリの並行インストール用パッケージを利用して、PHP 8.4関連パッケージをインストールした。

### 確認コマンド

```bash
php -v
rpm -qa | grep '^php84'
```

### 実行結果

通常の `php` コマンドでは、引き続きPHP 7.4.33が使用されていた。

```text
PHP 7.4.33 (cli)
```

PHP 8.4はRemiの並行インストール用ディレクトリに配置された。

```text
/opt/remi/php84/root/usr/bin/php
```

### 確認内容

- 通常の `php` コマンドではPHP 7.4.33が使用されている。
- PHP 8.4は別の実行ファイルとして配置されている。
- PHP 7.4を置き換えることなく、PHP 8.4を追加できた。

### 結果

Remiリポジトリの並行インストール用パッケージを利用し、PHP 7.4とPHP 8.4を同一サーバーに共存させることができた。

---

## 4. PHP 8.4-FPMの導入と起動

### 目的

PHP 8.4をApacheから利用することを想定し、PHP-FPMを導入する。

### 主な設定ファイル

```text
/etc/opt/remi/php84/php-fpm.conf
/etc/opt/remi/php84/php-fpm.d/www.conf
```

### PHP 8.4-FPMのソケット

```text
/var/opt/remi/php84/run/php-fpm/www.sock
```

### 実施内容

PHP 8.4-FPMサービスを有効化し、起動した。

```bash
sudo systemctl enable --now php84-php-fpm
```

サービスの状態を確認した。

```bash
sudo systemctl status php84-php-fpm
```

### 確認内容

- PHP 8.4-FPMサービスが起動した。
- サービスの自動起動が有効になった。
- PHP 7.4-FPMとは別のPHP 8.4-FPM環境が用意された。

### 結果

PHP 8.4-FPMの導入とサービスの起動まで完了した。

---

## 5. Zabbix 7.0リポジトリの追加

### 目的

DNFからZabbix 7.0のパッケージを取得できるようにする。

### 導入したパッケージ

```text
zabbix-release-7.0-7.el10.noarch
```

### 設定ファイル

```text
/etc/yum.repos.d/zabbix.repo
```

### 確認コマンド

```bash
dnf repolist --enabled
```

### 確認内容

- Zabbix 7.0用リポジトリが追加されている。
- DNFからZabbix関連パッケージを取得できる状態になった。

### 結果

Zabbix公式リポジトリの追加が完了した。

---

## 6. Zabbix Serverの個別インストール

### 目的

Zabbix Serverを既存LAMPサーバーに導入する。

### 実行コマンド

```bash
sudo dnf install zabbix-server-mysql
```

### 導入された主なパッケージ

- `zabbix-server-mysql`
- `OpenIPMI-libs`
- `fping`
- `libtool-ltdl`
- `mariadb-connector-c`
- `net-snmp-libs`
- `unixODBC`

### 実行結果

Zabbix Serverと依存パッケージのインストールが完了した。

### 確認内容

Zabbix Serverのサービスが登録されたことを確認した。

ただし、この段階ではサービスの起動や監視設定には進んでいない。

### 結果

Zabbix Serverのパッケージ導入まで完了した。

---

## 7. Zabbix SQLスクリプトの導入

### 目的

Zabbix Server用のデータベース構造を作成するため、SQLスクリプトを導入する。

### 実行コマンド

```bash
sudo dnf install zabbix-sql-scripts
```

### SQLファイル

```text
/usr/share/zabbix-sql-scripts/mysql/server.sql.gz
```

### 実行結果

Zabbix Server用のSQLスクリプトが配置された。

### 結果

データベースの初期構築に必要なSQLファイルを用意できた。

---

## 8. Zabbix用MySQLデータベースの作成

### 目的

Zabbix Server用に、WordPressとは別のデータベースとユーザーを作成する。

### データベースの作成

実行したSQL：

```sql
CREATE DATABASE zabbix
CHARACTER SET utf8mb4
COLLATE utf8mb4_bin;
```

### MySQLユーザーの作成

```sql
CREATE USER 'zabbix'@'localhost'
IDENTIFIED BY '設定したパスワード';
```

### アクセス権限の付与

```sql
GRANT ALL PRIVILEGES ON zabbix.*
TO 'zabbix'@'localhost';
```

### 設定内容

| 項目 | 設定値 |
|---|---|
| データベース名 | zabbix |
| ユーザー名 | zabbix |
| ホスト | localhost |
| 文字コード | utf8mb4 |
| 照合順序 | utf8mb4_bin |

※実際に設定したパスワードはセキュリティ上、記載していない。

### 確認内容

- Zabbix専用データベースを作成した。
- Zabbix専用ユーザーを作成した。
- `zabbix` データベースに対する権限を付与した。
- WordPress用の `wordpress` データベースと `wpuser` は引き続き分離されていた。

### 結果

Zabbix用のデータベースとユーザーの作成が完了した。

---

## 9. ZabbixデータベースへのSQLインポート

### 目的

Zabbix Serverが使用するテーブルを作成する。

### 事前設定

SQLスクリプトのインポートに先立ち、MySQLの設定を一時的に変更した。

実行したSQL：

```sql
SET GLOBAL log_bin_trust_function_creators = 1;
```

### SQLインポート

実行したコマンド：

```bash
zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | mysql --default-character-set=utf8mb4 -uzabbix -p zabbix
```

### 発生した問題：インポートの中断

最初のインポートでは処理を中断したため、一部のテーブルがデータベース内に残った。

その状態で再度インポートしたところ、既存テーブルと重複してエラーが発生した。

### 対応

Zabbix専用データベースを削除して再作成し、SQLスクリプトを最初からインポートし直した。

### 確認コマンド

```sql
USE zabbix;
SHOW TABLES;
```

テーブル数も確認した。

```sql
SELECT COUNT(*)
FROM information_schema.tables
WHERE table_schema = 'zabbix';
```

### 実行結果

```text
203
```

### 確認内容

- Zabbix用のテーブルが作成された。
- テーブル数は203件だった。
- データベースの構造が作成されていることを確認した。

### 結果

Zabbix用データベースへのSQLインポートが完了した。

---

## 10. 構成方針の変更

### 目的

課題の要件と当初の構成を再確認し、適切な監視環境の構成を検討する。

### 課題要件の再確認

課題には、次の要件が記載されていた。

```text
LAMP環境とは別にサーバを用意し、
下記いずれかの監視ソフトウェアを用いてLAMP環境を監視する。
```

この要件から、監視サーバーは既存のLAMPサーバーとは別に用意する必要があると判断した。

そのため、既存LAMPサーバーにZabbix Serverを追加する当初の方針を変更した。

### 変更前の構成

```text
既存LAMPサーバー
├── Apache
├── PHP 7.4
├── PHP 8.4
├── MySQL
├── WordPress
└── Zabbix Server
```

### 変更後の構成

```text
サーバー1：既存LAMPサーバー
├── Apache
├── PHP 7.4
├── MySQL
├── WordPress
└── Zabbix Agent 2

サーバー2：新規監視サーバー
├── Zabbix Server 7.0
├── Zabbix Webフロントエンド
├── PHP
└── MySQL
```

### 変更理由

- 課題要件に合わせて監視サーバーを別途用意するため。
- WordPressの動作環境を不要な変更から保護するため。
- 既存サーバーにPHP 8.4を追加して共存させる必要がなくなったため。
- 監視対象サーバーと監視サーバーの役割を明確に分離するため。

### 結果

既存LAMPサーバーへのZabbix Server構築を中止し、新規監視サーバーを用意する2台構成へ方針を変更した。

---

## 11. PHP 8.4関連設定の退避

### 目的

既存LAMPサーバーのApache設定を元のPHP 7.4環境に戻すため、PHP 8.4関連の設定をApacheの読み込み対象から退避する。

### 対象となった設定ファイル

```text
/etc/httpd/conf.d/php84-php.conf
/etc/systemd/system/httpd.service.d/php84-php-fpm.conf
```

これらはPHP 8.4とApacheの連携を想定して追加した設定である。

### 実施内容

設定ファイルをバックアップ用ディレクトリに移動し、Apacheが通常の設定読み込み時に参照しない状態にした。

また、PHP 8.4-FPMサービスを停止し、自動起動を無効にした。

```bash
sudo systemctl disable --now php84-php-fpm
```

systemdの設定を再読み込みした。

```bash
sudo systemctl daemon-reload
```

### Apacheの再起動

```bash
sudo systemctl restart httpd
```

### 確認コマンド

```bash
sudo systemctl status httpd
```

### 確認内容

- PHP 8.4関連のApache設定を読み込み対象から退避した。
- PHP 8.4-FPMを停止した。
- Apacheが正常に再起動した。
- 既存のWordPress用PHP 7.4環境を維持できた。

### 結果

PHP 8.4関連のApache設定を退避し、既存LAMP環境をPHP 7.4中心の構成に戻した。

なお、PHP 7.4とPHP 8.4をVirtualHost単位で振り分ける最終構成や、Zabbix Web画面の表示確認までは実施していない。

---

## 12. PHP 8.4関連パッケージの削除

### 目的

新規監視サーバー側にPHP環境を構築する方針に変更したため、既存LAMPサーバーに追加したPHP 8.4関連パッケージを整理する。

### 削除前の確認

インストール済みのPHP 8.4関連パッケージを確認した。

```bash
rpm -qa | grep '^php84'
```

### 削除後の確認

```bash
rpm -qa | grep '^php84'
```

### 確認内容

PHP 8.4関連パッケージが表示されないことを確認した。

一方、PHP 7.4関連パッケージは残っていることを確認した。

```bash
rpm -qa | grep '^php'
```

### 結果

既存LAMPサーバーからPHP 8.4関連パッケージを削除し、PHP 7.4環境を維持した。

---

## 13. Zabbix関連パッケージの削除

### 目的

既存LAMPサーバーにZabbix Serverを残す必要がなくなったため、Zabbix関連パッケージを削除する。

### 削除対象

- `zabbix-server-mysql`
- `zabbix-sql-scripts`
- `zabbix-release`
- Zabbix Serverの導入時に追加された依存パッケージ

### 実施内容

DNFの削除トランザクションを確認し、Zabbix関連パッケージと不要になる依存パッケージを削除した。

### 削除後の確認

```bash
rpm -qa | grep -i zabbix
```

### 実行結果

Zabbix関連パッケージが表示されないことを確認した。

サービスも確認した。

```bash
systemctl status zabbix-server
```

実行結果：

```text
Unit zabbix-server.service could not be found.
```

### 結果

Zabbix Server関連パッケージとサービスが削除されたことを確認した。

---

## 14. Zabbix用データベースとユーザーの削除

### 目的

Zabbix Serverの削除に伴い、既存LAMPサーバーに作成したZabbix専用データベースとユーザーを削除する。

### MySQL設定の復元

SQLインポート時に一時的に有効化していた設定を無効に戻した。

```sql
SET GLOBAL log_bin_trust_function_creators = 0;
```

### データベースの削除

```sql
DROP DATABASE zabbix;
```

### ユーザーの削除

```sql
DROP USER 'zabbix'@'localhost';
```

### 削除後の確認

データベース一覧を確認した。

```sql
SHOW DATABASES;
```

ユーザーも確認した。

```sql
SELECT User, Host
FROM mysql.user
WHERE User = 'zabbix';
```

### 実行結果

- `zabbix` データベースが削除された。
- `zabbix` ユーザーが削除された。
- `wordpress` データベースは残っている。
- `hbtask` データベースも残っている。
- MySQLのシステムデータベースは維持されている。

### 結果

Zabbix用データベースとユーザーの削除が完了した。

---

## 15. 残存ファイルの確認

### 目的

パッケージやデータベースの削除後、Zabbix関連の設定ファイルやディレクトリが残っていないか確認する。

### 確認した場所

```text
/etc/zabbix
/var/log/zabbix
/etc/yum.repos.d
/var/cache/dnf
```

### 確認コマンド

```bash
sudo find /etc -maxdepth 3 -iname '*zabbix*' -print
sudo find /var -maxdepth 3 -iname '*zabbix*' -print
```

### 確認結果

- `/etc/zabbix` は空になっていたため、ディレクトリを削除した。
- `/var/log/zabbix` は存在しなかった。
- DNFのキャッシュディレクトリにはZabbix関連のキャッシュが残っていた。

DNFのキャッシュはパッケージ管理用のデータであり、稼働中のZabbix Serverや設定ファイルとは異なるため、今回の作業では無理に削除しない方針とした。

### 結果

Zabbixの設定ディレクトリを整理し、残存するキャッシュについても確認した。

---

## 16. 既存LAMP環境の動作確認

### 目的

Zabbix関連パッケージやPHP 8.4関連設定の削除によって、既存のLAMP環境に影響が出ていないことを確認する。

### PHPの確認

```bash
php -v
```

確認結果：

```text
PHP 7.4.33
```

PHP 7.4が引き続き利用できることを確認した。

### Apacheの確認

```bash
sudo systemctl status httpd
```

確認結果：

- Apacheのサービスがactive (running)となっている。
- PHP 8.4関連設定の退避後も正常に起動している。

### MySQLの確認

```bash
sudo systemctl status mysqld
```

確認結果：

- MySQLのサービスがactive (running)となっている。

### データベースの確認

```sql
SHOW DATABASES;
```

確認結果：

- `wordpress` データベースが存在する。
- `hbtask` データベースが存在する。
- `zabbix` データベースは削除されている。

### WordPressの表示確認

ブラウザからWordPressにアクセスした。

```text
http://yuto-hbtask.local/blog/
```

確認結果：

- WordPressのページが正常に表示された。
- 既存のWordPress環境が維持されていることを確認した。

### 結果

Zabbix関連の削除後も、既存のPHP 7.4・Apache・MySQL・WordPress環境が正常に動作していることを確認した。

---

### 総合結果

当初は既存LAMPサーバーへのZabbix導入を試み、PHP 7.4とPHP 8.4の共存、Zabbix Serverのインストール、専用データベースの作成まで進めた。

しかし、課題要件を再確認した結果、監視サーバーを別途用意する必要があると判断し、2台構成へ方針を変更した。

その後、PHP 8.4関連設定やZabbix関連パッケージ、データベースを整理・削除した。

最終的に、既存のLAMP環境とWordPressが正常に動作していることを確認した。

今回の作業はZabbix監視環境の完成ではなく、構築の試行と構成変更、およびロールバックの記録として扱う。

---

## 18. 学んだこと

- Remiリポジトリの並行インストール用パッケージを利用することで、異なるPHPバージョンを同一サーバーに共存させられることを学んだ。
- PHP-FPMを利用することで、PHPの処理をApacheから分離して実行できることを学んだ。
- ApacheからPHP-FPMを利用するには、ソケットなどの接続設定が必要になることを学んだ。
- Zabbix Serverの構築には、パッケージのインストールだけでなく、専用データベースの作成とSQLスクリプトのインポートが必要になることを学んだ。
- SQLインポートを途中で中断すると、一部のテーブルが残り、再インポート時に重複エラーが発生する場合があることを学んだ。
- パッケージを削除しても、データベースや設定ファイル、キャッシュなどが別途残る場合があることを学んだ。
- 既存のWeb環境に新しいサービスを追加する際は、既存環境への影響を考慮した構成設計が重要であることを学んだ。
- 構築作業を進める前に、課題の要件と最終的な構成を確認することが重要だと学んだ。

---

## 参考資料

### 1. Zabbix公式資料

- Zabbix公式サイト  
  https://www.zabbix.com/

- Zabbix 7.0 マニュアル  
  https://www.zabbix.com/documentation/7.0/

- Zabbixインストール手順  
  https://www.zabbix.com/download

### 2. Remi公式資料

- Remi's RPM repository  
  https://rpms.remirepo.net/

### 3. PHP公式資料

- PHP公式マニュアル  
  https://www.php.net/manual/ja/

### 4. MySQL公式資料

- MySQL 8.4 Reference Manual  
  https://dev.mysql.com/doc/refman/8.4/en/