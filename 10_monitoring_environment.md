# 10. Zabbix 7.0 Setup

## 目的

Zabbix 7.0を使用して、LAMPサーバーの稼働状況や各サービスの状態を監視するための環境を構築する。

監視サーバーにはAlmaLinuxを使用し、Zabbix Server、MariaDB、PHP、Nginxをインストールする。また、監視サーバーとLAMPサーバーの両方にZabbix Agent 2を導入し、監視データを取得できるようにする。

## 作業内容

- AlmaLinuxにZabbix 7.0の公式リポジトリを登録
- PHP 8.4のインストール
- Zabbix Server、Zabbix Web、Nginxのインストール
- MariaDBのインストールとデータベースの作成
- Zabbix Serverの設定
- PHP-FPMとNginxの設定
- 監視サーバーとLAMPサーバーへのZabbix Agent 2の導入
- ファイアウォールの設定
- Zabbix Webインターフェースの初期セットアップ
- LAMPサーバーの監視対象への登録
- サービスの起動状態と通信状態の確認

## 確認・調査した内容

### 1. 監視サーバーの環境構築

Zabbix Serverを動作させる監視サーバーを構築する。

OSにはAlmaLinuxを使用し、ホスト名は `zabbix-monitor` とする。

#### 実行したコマンド

```bash
cat /etc/os-release
hostnamectl
ip -br addr
ip route
uname -m
```

#### 実行結果

- OS：AlmaLinux
- ホスト名：`zabbix-monitor`
- IPアドレス：`192.168.70.2/24`
- デフォルトゲートウェイ：`192.168.70.1`
- アーキテクチャ：aarch64

#### 補足

監視サーバーとLAMPサーバーは同じネットワーク内で通信する構成とする。

### 2. Zabbix公式リポジトリの登録

Zabbix 7.0をインストールするため、公式リポジトリを登録する。

#### 実行したコマンド

```bash
sudo rpm -Uvh https://repo.zabbix.com/zabbix/7.0/alma/10/x86_64/zabbix-release-latest-7.0.el10.noarch.rpm
sudo dnf clean all
sudo dnf repolist --all | grep -i zabbix
```

#### 実行結果

- Zabbix 7.0の公式リポジトリが登録された。
- Zabbixリポジトリが有効になった。

#### 補足

Zabbixのパッケージを公式リポジトリからインストールできるようにする。

### 3. PHP 8.4のインストール

Zabbix Webインターフェースを動作させるため、PHPと必要な拡張モジュールをインストールする。

#### 実行したコマンド

```bash
sudo dnf install -y php8.4 php8.4-cli php8.4-common php8.4-fpm php8.4-gd php8.4-mbstring php8.4-mysqlnd php8.4-xml php8.4-bcmath php8.4-ldap php8.4-opcache
```

#### 実行結果

```bash
php -v
```

- PHP 8.4.28がインストールされた。
- PHP CLIが使用できるようになった。
- Zend OPcacheが有効になった。

```bash
php -m
```

- bcmath
- gd
- mbstring
- mysqli
- mysqlnd
- PDO
- pdo_mysql
- XML関連モジュール

#### 補足

Zabbix WebインターフェースではPHPを使用するため、データベース接続や画面表示に必要な拡張モジュールを導入する。

### 4. Zabbix関連パッケージとNginxのインストール

Zabbix Server、Zabbix Webインターフェース、Zabbix Agent 2、Nginxをインストールする。

#### 実行したコマンド

```bash
sudo dnf install -y zabbix-server-mysql zabbix-web-mysql zabbix-nginx-conf zabbix-sql-scripts zabbix-agent2 zabbix-get nginx
```

#### 実行結果

- Zabbix Server 7.0.32
- Zabbix Web 7.0.32
- Zabbix Agent 2 7.0.32
- Nginx 1.26.3

各パッケージがインストールされた。

#### 補足

`zabbix-server-mysql` はMariaDBを使用するZabbix Serverのパッケージである。

`zabbix-web-mysql` はWebインターフェース、`zabbix-agent2` は監視対象から情報を取得するためのエージェントである。

### 5. MariaDBのインストール

Zabbix Serverの監視データや設定情報を保存するため、MariaDBをインストールする。

#### 実行したコマンド

```bash
sudo dnf install -y mariadb-server
sudo systemctl enable --now mariadb
sudo systemctl status mariadb
```

#### 実行結果

- MariaDB 10.11.19がインストールされた。
- MariaDBサービスが起動した。
- サービスが自動起動するように設定された。

#### 補足

Zabbix Serverでは、監視対象の情報や取得した監視データをデータベースに保存する。

### 6. Zabbixデータベースの初期化

Zabbix Serverが使用するデータベースとユーザーを作成する。

データベース名とユーザー名は `zabbix` とし、文字コードには `utf8mb4`、照合順序には `utf8mb4_bin` を使用する。

#### 実行したコマンド

```bash
sudo mariadb-secure-installation
```

MariaDBの初期セキュリティ設定を行う。

続いてMariaDBにログインする。

```bash
sudo mariadb
```

#### 作業内容

- Zabbix用データベースの作成
- Zabbix用データベースユーザーの作成
- データベースへの権限付与
- データベースの文字コードと照合順序の設定

#### Zabbixデータベースの初期データ投入

ZabbixのSQLファイルを使用して、テーブルや初期データを作成する。

```bash
rpm -ql zabbix-sql-scripts | grep -E 'server\.sql\.gz$'
ls -lh /usr/share/zabbix-sql-scripts/mysql/server.sql.gz
gzip -t /usr/share/zabbix-sql-scripts/mysql/server.sql.gz
```

SQLファイルをMariaDBにインポートする。

```bash
zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | mariadb --default-character-set=utf8mb4 -u zabbix -p zabbix
```

#### 実行結果

- Zabbix用データベースが作成された。
- SQLファイルのインポートが完了した。
- Zabbix用データベースに203個のテーブルが作成された。

#### 補足

Zabbix Serverを起動する前に、データベースと初期テーブルを準備しておく必要がある。

### 7. Zabbix Serverの設定

Zabbix ServerがMariaDBに接続できるように設定する。

設定ファイルは `/etc/zabbix/zabbix_server.conf` を使用する。

#### 設定ファイル

```bash
sudo vi /etc/zabbix/zabbix_server.conf
```

#### 設定内容

```ini
LogFile=/var/log/zabbix/zabbix_server.log
DBHost=localhost
DBName=zabbix
DBUser=zabbix
DBPassword=設定したパスワード
```

#### 実行したコマンド

```bash
sudo grep -E '^[[:space:]]*(LogFile|DBHost|DBName|DBUser|ListenPort)=' /etc/zabbix/zabbix_server.conf
```

#### 実行結果

- ログファイルの保存先：`/var/log/zabbix/zabbix_server.log`
- データベース接続先：`localhost`
- データベース名：`zabbix`
- データベースユーザー：`zabbix`

#### 補足

`DBPassword` にはMariaDBで作成したZabbix用ユーザーのパスワードを設定する。

パスワードは設定ファイルに記述するが、セキュリティ上の理由から記録には値を記載しない。

### 8. PHP-FPMの設定

Zabbix WebインターフェースからPHPを実行できるように、PHP-FPMを設定する。

設定ファイルは `/etc/php-fpm.d/zabbix.conf` を使用する。

#### 設定内容

```ini
[zabbix]
user = apache
group = apache

listen = /run/php-fpm/zabbix.sock
listen.acl_users = apache,nginx
listen.allowed_clients = 127.0.0.1

pm = dynamic
pm.max_children = 50
pm.start_servers = 5
pm.min_spare_servers = 5
pm.max_spare_servers = 35
pm.max_requests = 200
```

#### 実行したコマンド

```bash
sudo grep -nE '^\[|^user|^group|^listen|^pm' /etc/php-fpm.d/zabbix.conf
```

#### 実行結果

- PHP-FPMの実行ユーザーとグループが設定された。
- Nginxとの接続にUnixソケットを使用する。
- PHP-FPMのプロセス管理方式はdynamicに設定された。

#### 補足

NginxからPHP-FPMへ処理を渡すことで、Zabbix WebインターフェースのPHP処理を実行する。

### 9. Nginxの設定

Zabbix Webインターフェースにアクセスできるように、Nginxを設定する。

設定ファイルは `/etc/nginx/conf.d/zabbix.conf` を使用する。

#### 設定内容

```nginx
server {
    listen 8080;
    server_name _;

    root /usr/share/zabbix;
    index index.php;

    location ~ \.php$ {
        fastcgi_pass unix:/run/php-fpm/zabbix.sock;
        fastcgi_index index.php;
        fastcgi_param DOCUMENT_ROOT /usr/share/zabbix;
    }
}
```

#### 実行したコマンド

```bash
sudo nginx -t
```

#### 実行結果

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

#### 補足

Nginxは8080番ポートでZabbix Webインターフェースへのアクセスを受け付ける。

PHPの処理はPHP-FPMのUnixソケットを通して実行する。

### 10. 監視サーバーへのZabbix Agent 2の導入

監視サーバー自身のCPUやメモリ、ディスクなどの情報も取得できるように、Zabbix Agent 2を導入する。

#### 実行したコマンド

```bash
sudo dnf install -y zabbix-agent2
sudo systemctl enable --now zabbix-agent2
```

#### 設定内容

Zabbix Agent 2の設定ファイルは `/etc/zabbix/zabbix_agent2.conf` を使用する。

```ini
Server=127.0.0.1
ServerActive=127.0.0.1
Hostname=Zabbix server
```

#### 実行結果

- Zabbix Agent 2がインストールされた。
- 監視サーバー上でAgent 2が起動した。
- 監視サーバー自身の情報を取得できるようにした。

#### 補足

監視サーバー自身も監視対象にすることで、Zabbix Serverの稼働状況やリソース使用量を確認できる。

### 11. LAMPサーバーへのZabbix Agent 2の導入

LAMPサーバーのCPU、メモリ、ディスク、各サービスの状態を監視するため、LAMPサーバーにもZabbix Agent 2を導入する。

#### 設定ファイル

`/etc/zabbix/zabbix_agent2.conf`

#### 設定内容

```ini
Server=192.168.70.2
ServerActive=192.168.70.2
Hostname=LAMP-Server
```

#### 実行したコマンド

```bash
sudo zabbix_agent2 -T -c /etc/zabbix/zabbix_agent2.conf
```

#### 実行結果

```text
Validating configuration file: "/etc/zabbix/zabbix_agent2.conf"
Validation successful
```

#### 補足

`Server` はパッシブチェックで接続を許可するZabbix ServerのIPアドレス、`ServerActive` はアクティブチェックで接続するZabbix ServerのIPアドレスを指定する。

`Hostname` はZabbix Webインターフェースに登録するホスト名と一致させる。

今回のホスト名は `LAMP-Server` とする。

### 12. Zabbix Getのインストール

Zabbix Agent 2から監視データを取得できるか、コマンドラインから確認するためにZabbix Getを使用する。

#### 実行したコマンド

```bash
sudo dnf install -y zabbix-get
```

#### 実行結果

Zabbix Getがインストールされた。

#### Agent 2の応答確認

```bash
zabbix_get -s 127.0.0.1 -k agent.ping
zabbix_get -s 127.0.0.1 -k system.hostname
zabbix_get -s 127.0.0.1 -k system.uptime
```

#### 実行結果

- `agent.ping`：`1`
- `system.hostname`：`zabbix-monitor`
- `system.uptime`：稼働時間が数値で返された。

#### 補足

`agent.ping` が `1` を返すことで、Zabbix Agent 2が応答していることを確認できる。

### 13. ファイアウォールの設定

Zabbix Serverと監視対象サーバーが通信できるように、ファイアウォールを設定する。

#### 使用するポート

| ポート番号 | 用途 |
|---|---|
| 80/tcp | Nginx |
| 8080/tcp | Zabbix Webインターフェース |
| 10050/tcp | Zabbix Agent 2 |
| 10051/tcp | Zabbix Server |

#### 実行したコマンド

```bash
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all
sudo firewall-cmd --permanent --list-all
```

#### 実行結果

- 使用中のゾーン：`public`
- ネットワークインターフェース：`enp0s1`
- 許可ポート：`8080/tcp`、`10051/tcp`
- HTTP、SSHなどのサービスが許可された。

#### 補足

Zabbix Webインターフェースへのアクセスには8080番ポートを使用する。

Zabbix Agent 2からZabbix Serverへの通信には10051番ポートを使用する。

### 14. Zabbix Webインターフェースの初期セットアップ

NginxとPHP-FPMを起動し、ブラウザからZabbix Webインターフェースにアクセスする。

#### 実行したコマンド

```bash
sudo systemctl enable --now zabbix-server nginx php-fpm
```

#### アクセス先

```text
http://192.168.70.2:8080/
```

#### 作業内容

WebブラウザからZabbix Webインターフェースにアクセスし、初期セットアップを行う。

- PHPの前提条件を確認
- データベース接続情報を入力
- Zabbix Serverの接続情報を設定
- タイムゾーンを設定
- 初期セットアップを完了

#### 実行結果

Zabbix Webインターフェースの初期セットアップが完了し、ダッシュボードが表示された。

### 15. LAMPサーバーの監視対象登録

Zabbix WebインターフェースからLAMPサーバーを監視対象として登録する。

#### 設定内容

| 項目 | 設定値 |
|---|---|
| ホスト名 | `LAMP-Server` |
| インターフェース | Agent |
| IPアドレス | LAMPサーバーのIPアドレス |
| ポート | 10050 |
| テンプレート | Linux monitoring template |

#### 作業内容

- ホストを新規登録
- ホスト名を `LAMP-Server` に設定
- Zabbix Agent 2のインターフェースを設定
- Linux監視用テンプレートをリンク
- ホストを有効化

#### 補足

Linux監視用テンプレートを使用することで、CPU、メモリ、ディスク、ネットワークなどの基本的な情報を取得できる。

Apache、PHP-FPM、MySQL、Nginx、MariaDBなどのサービスについては、標準テンプレートだけでは不足する監視項目を追加する。

### 16. サービスの起動状態と待ち受けポート

Zabbix Serverと関連サービスが正常に動作するように、各サービスの起動状態と待ち受けポートを確認する。

#### 実行したコマンド

```bash
systemctl is-active zabbix-server nginx php-fpm mariadb zabbix-agent2
systemctl is-enabled zabbix-server nginx php-fpm mariadb zabbix-agent2
```

#### 実行結果

各サービスが起動状態となり、自動起動が有効になった。

#### 待ち受けポートの確認

```bash
sudo ss -lntp
```

#### 実行結果

| ポート番号 | プロセス | 用途 |
|---|---|---|
| 22 | sshd | SSH |
| 80 | nginx | HTTP |
| 8080 | nginx | Zabbix Web |
| 3306 | mariadbd | MariaDB |
| 10050 | zabbix_agent2 | Zabbix Agent 2 |
| 10051 | zabbix_server | Zabbix Server |

#### 補足

Zabbix Serverは10051番ポート、Zabbix Agent 2は10050番ポートで通信を受け付ける。

### 17. Webインターフェースの応答確認

NginxがZabbix WebインターフェースへのHTTPリクエストに応答するか確認する。

#### 実行したコマンド

```bash
curl -I http://127.0.0.1:8080/
```

#### 実行結果

```text
HTTP/1.1 200 OK
Server: nginx/1.26.3
X-Powered-By: PHP/8.4.28
Content-Type: text/html; charset=UTF-8
```

#### 補足

HTTPステータスコード `200 OK` が返ることで、NginxからZabbix WebインターフェースへのHTTPアクセスが正常に応答していることが分かる。

### 18. Zabbix Serverのログ確認

Zabbix Serverの起動状況や監視対象との通信状態を確認するため、ログを確認する。

#### 実行したコマンド

```bash
sudo tail -n 100 /var/log/zabbix/zabbix_server.log
```

#### 実行結果

- Zabbix Serverの起動ログが出力された。
- データベースのバージョン情報が出力された。
- 各種ワーカープロセスが起動した。
- LAMP-Serverとの通信に関するログが出力された。

#### 補足

ログには監視対象との通信エラーやアイテムの取得エラーなども記録される。

監視対象との接続が一時的に不安定になった場合や、アイテムの取得に失敗した場合は、ログを確認して原因を調査する。

## 学んだこと

- Zabbix Serverは、監視データを取得・管理する中心となるサービスである。
- MariaDBにはZabbixの設定情報や監視データが保存される。
- NginxとPHP-FPMを組み合わせることで、Zabbix Webインターフェースを動作させられる。
- Zabbix Agent 2を監視対象サーバーに導入することで、CPUやメモリなどの情報を取得できる。
- Zabbix Getを使用すると、Agent 2が返す値をコマンドラインから確認できる。
- Zabbix ServerとAgent 2の通信には、ファイアウォールのポート設定が必要になる。
- Linux監視用テンプレートを使用することで基本的なリソース監視を行えるが、ApacheやMySQLなどのサービス監視には追加のアイテムやトリガーが必要になる。
- Zabbix Serverのログを確認することで、サービスの起動状態や監視対象との通信状況を調査できる。

## 参考資料

- [Zabbix Documentation](https://www.zabbix.com/documentation/7.0/en/manual)
- [Zabbix Official Repository](https://repo.zabbix.com/)
- [AlmaLinux Documentation](https://wiki.almalinux.org/)
- [MariaDB Documentation](https://mariadb.com/kb/en/documentation/)
- [Nginx Documentation](https://nginx.org/en/docs/)
- [PHP Manual](https://www.php.net/manual/en/)
