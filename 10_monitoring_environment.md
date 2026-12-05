# 10. Zabbix 7.0 Setup

## 目的

Zabbix 7.0を監視サーバーに導入し、Webインターフェースからサーバーの稼働状況やリソース使用状況を監視できる環境を構築する。

また、監視サーバーと監視対象となるLAMPサーバーの両方にZabbix Agent 2を導入し、Zabbix Serverから各サーバーの情報を取得できるようにする。

WebインターフェースにはNginxとPHP-FPM、データベースにはMariaDBを使用する。

## 作業内容

- Zabbix公式リポジトリの登録
- PHP 8.4と必要な拡張モジュールのインストール
- Zabbix Server関連パッケージのインストール
- Nginxのインストール
- MariaDBのインストールと初期設定
- Zabbix用データベースの準備
- Zabbixデータベースの初期化
- Zabbix Serverのデータベース接続設定
- PHP-FPMの設定
- Nginxの設定
- 監視サーバーへのZabbix Agent 2の導入
- LAMPサーバーへのZabbix Agent 2の導入
- Zabbix Getのインストール
- ファイアウォールの設定
- 各サービスの起動と自動起動設定
- Zabbix Webインターフェースの初期セットアップ
- LAMPサーバーの監視対象登録
- Zabbix ServerとAgent 2の通信確認

## 確認・調査した内容

### 1. 監視サーバーの環境構築

Zabbixを導入するサーバーのOSやホスト名、ネットワーク情報を確認した。

#### OS情報

- OS：AlmaLinux 10.3
- ホスト名：`zabbix-monitor`
- 仮想化環境：QEMU
- CPUアーキテクチャ：`aarch64`

OS情報を確認するため、以下のコマンドを実行した。

```bash
cat /etc/os-release
```

CPUアーキテクチャを確認した。

```bash
uname -m
```

ホスト名や仮想化環境などの情報を確認した。

```bash
hostnamectl
```

#### ホスト名の設定

監視サーバーを識別しやすくするため、ホスト名を `zabbix-monitor` に設定した。

```bash
sudo hostnamectl set-hostname zabbix-monitor
```

#### ネットワーク情報

ネットワークインターフェースとIPアドレスを確認した。

```bash
ip -br addr
```

ルーティング情報を確認した。

```bash
ip route
```

設定されたネットワーク情報：

| 項目 | 設定値 |
|---|---|
| インターフェース | enp0s1 |
| IPアドレス | 192.168.70.2/24 |
| デフォルトゲートウェイ | 192.168.70.1 |

### 2. Zabbix公式リポジトリの登録

Zabbix関連パッケージをDNFからインストールするため、Zabbix公式リポジトリを登録した。

ZabbixのリリースパッケージをRPMコマンドでインストールした。

実行したコマンド：

```bash
rpm -Uvh https://repo.zabbix.com/zabbix/7.0/alma/10/x86_64/zabbix-release-latest-7.0.el10.noarch.rpm
```

このパッケージによって、Zabbixのパッケージリポジトリ設定が追加される。

リポジトリ設定ファイル：

- `/etc/yum.repos.d/zabbix.repo`

### 3. PHP 8.4のインストール

Zabbix Webインターフェースを動作させるため、PHP 8.4と必要な拡張モジュールをインストールした。

PHP-FPMは、Nginxから受け取ったPHPの処理を実行するために使用する。

また、データベース接続や文字列処理、画像処理などに必要な拡張モジュールも合わせて導入した。

実行したコマンド：

```bash
sudo dnf install -y php8.4 php8.4-cli php8.4-fpm php8.4-mysqlnd php8.4-bcmath php8.4-mbstring php8.4-gd php8.4-xml php8.4-opcache
```

#### インストールした主なパッケージ

| パッケージ | 役割 |
|---|---|
| php8.4 | PHP本体 |
| php8.4-cli | コマンドラインからPHPを実行する機能 |
| php8.4-fpm | PHP-FPMによるPHP実行機能 |
| php8.4-mysqlnd | MySQL/MariaDB接続機能 |
| php8.4-bcmath | 任意精度の計算機能 |
| php8.4-mbstring | マルチバイト文字列処理 |
| php8.4-gd | 画像処理機能 |
| php8.4-xml | XML処理機能 |
| php8.4-opcache | PHPの実行性能を改善する機能 |

### 4. Zabbix関連パッケージとNginxのインストール

Zabbix Server、Webインターフェース、Agent 2などをインストールした。

Webインターフェースを公開するため、Nginxも合わせて導入した。

実行したコマンド：

```bash
sudo dnf install zabbix-server-mysql zabbix-web-mysql zabbix-nginx-conf zabbix-sql-scripts zabbix-agent2 nginx
```

#### インストールした主なパッケージ

| パッケージ | 役割 |
|---|---|
| zabbix-server-mysql | MariaDB/MySQLを使用するZabbix Server |
| zabbix-web-mysql | MariaDB/MySQL対応のWebインターフェース |
| zabbix-nginx-conf | Nginx用のZabbix設定 |
| zabbix-sql-scripts | データベース初期化用SQLスクリプト |
| zabbix-agent2 | 監視対象の情報を取得するエージェント |
| nginx | Webインターフェースを配信するWebサーバー |

### 5. MariaDBのインストール

Zabbix Serverが収集した監視データや設定情報を保存するため、MariaDBを導入した。

実行したコマンド：

```bash
sudo dnf install mariadb-server
```

インストール後、MariaDBを起動した。

```bash
sudo systemctl start mariadb
```

OS起動時にMariaDBが自動起動するよう設定した。

```bash
sudo systemctl enable mariadb
```

#### MariaDBの初期セキュリティ設定

初期状態のデータベース環境を保護するため、セキュリティ設定を実施した。

```bash
sudo mariadb-secure-installation
```

MariaDBの管理画面へ接続する際には、以下のコマンドを使用した。

```bash
sudo mariadb
```

#### データベースの構成

Zabbix用のデータベースとユーザーは以下の構成とした。

| 項目 | 設定値 |
|---|---|
| データベース名 | zabbix |
| データベースユーザー | zabbix |
| 接続先 | localhost |
| 文字コード | utf8mb4 |
| 照合順序 | utf8mb4_bin |

Zabbix用ユーザーには、Zabbixデータベースに対する操作権限を設定した。

※データベースの作成・ユーザー作成・権限付与に使用した個別SQL文は、操作履歴に残っていないため掲載していない。

### 6. Zabbixデータベースの初期化

Zabbix Serverが使用するテーブルを作成するため、インストールされたSQLスクリプトを使用した。

最初に、SQLスクリプトの配置先を調べた。

実行したコマンド：

```bash
rpm -ql zabbix-sql-scripts | grep -E 'server\.sql\.gz$'
```

対象ファイル：

- `/usr/share/zabbix-sql-scripts/mysql/server.sql.gz`

ファイルのサイズを確認した。

```bash
ls -lh /usr/share/zabbix-sql-scripts/mysql/server.sql.gz
```

圧縮ファイルが正常であることを確認するため、gzipの検査を実行した。

```bash
gzip -t /usr/share/zabbix-sql-scripts/mysql/server.sql.gz
```

#### SQLスクリプトのインポート

圧縮されたSQLスクリプトを展開しながら、MariaDBのZabbixデータベースへインポートした。

実行したコマンド：

```bash
zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | mariadb --default-character-set=utf8mb4 -u zabbix -p zabbix
```

この処理によって、Zabbix Serverが使用するデータベースのテーブル構造を作成した。

インポート後、データベースには203個のテーブルが作成された。

### 7. Zabbix Serverの設定

Zabbix ServerからMariaDBへ接続するため、設定ファイルを編集した。

設定ファイル：

- `/etc/zabbix/zabbix_server.conf`

#### 設定ファイルのバックアップ

編集前の設定を保存するため、バックアップ用ディレクトリを作成した。

```bash
sudo mkdir -p /etc/zabbix/backup
```

設定ファイルをバックアップした。

```bash
sudo cp -a /etc/zabbix/zabbix_server.conf /etc/zabbix/backup/zabbix_server.conf.bak
```

#### データベース接続設定

設定ファイルを編集した。

```bash
sudo vi /etc/zabbix/zabbix_server.conf
```

主な設定項目：

| 設定項目 | 設定値 |
|---|---|
| LogFile | /var/log/zabbix/zabbix_server.log |
| DBHost | localhost |
| DBName | zabbix |
| DBUser | zabbix |
| DBPassword | 設定したパスワード |

`DBPassword`には、MariaDBで設定したZabbixユーザーのパスワードを指定した。

※パスワードはセキュリティ上の理由から記載していない。

#### Zabbix Serverの起動

設定後、Zabbix Serverを起動した。

```bash
sudo systemctl start zabbix-server
```

OS起動時に自動起動するよう設定した。

```bash
sudo systemctl enable zabbix-server
```

### 8. PHP-FPMの設定

NginxからPHPを実行できるようにするため、PHP-FPMの設定を行った。

Zabbix用のPHP-FPM設定ファイル：

- `/etc/php-fpm.d/zabbix.conf`

#### PHP-FPMの主な設定

| 設定項目 | 設定値 |
|---|---|
| Pool名 | zabbix |
| user | apache |
| group | apache |
| listen | /run/php-fpm/zabbix.sock |
| listen.acl_users | apache,nginx |
| listen.allowed_clients | 127.0.0.1 |
| pm | dynamic |
| pm.max_children | 50 |
| pm.start_servers | 5 |
| pm.min_spare_servers | 5 |
| pm.max_spare_servers | 35 |
| pm.max_requests | 200 |

PHP-FPMはUnixソケットを使用し、Nginxと連携する構成にした。

#### PHP-FPMの設定検査

設定ファイルに構文上の問題がないことを確認するため、以下を実行した。

```bash
php-fpm -t
```

設定ファイルのテストが成功したため、PHP-FPMを起動した。

```bash
sudo systemctl enable --now php-fpm
```

### 9. Nginxの設定

Zabbix Webインターフェースをブラウザから利用できるようにするため、Nginxの設定を行った。

設定ファイル：

- `/etc/nginx/conf.d/zabbix.conf`

#### 設定ファイルのバックアップ

編集前の設定ファイルをバックアップした。

```bash
sudo cp /etc/nginx/conf.d/zabbix.conf /etc/nginx/backup/zabbix.conf.bak
```

#### Nginxの設定

設定ファイルを編集した。

```bash
sudo vi /etc/nginx/conf.d/zabbix.conf
```

主な設定内容：

| 設定項目 | 設定値 |
|---|---|
| listen | 8080 |
| server_name | _ |
| root | /usr/share/zabbix |
| index | index.php |
| fastcgi_pass | unix:/run/php-fpm/zabbix.sock |

Nginxはポート8080でWebリクエストを受け付け、PHPの処理をPHP-FPMのUnixソケットへ転送する構成にした。

#### Nginxの設定検査

編集後、設定ファイルの構文を検査した。

```bash
nginx -t
```

構文検査が成功したため、Nginxの設定を再読み込みした。

```bash
sudo systemctl reload nginx
```

Nginxの自動起動も有効にした。

```bash
sudo systemctl enable --now nginx
```

### 10. 監視サーバーへのZabbix Agent 2の導入

監視サーバー自身のCPUやメモリなどの情報も取得できるようにするため、Zabbix Agent 2を導入した。

Zabbix Agent 2は、監視対象のOSやリソースに関する情報を取得し、Zabbix Serverへ提供する役割を持つ。

監視サーバーにもAgent 2を導入することで、Zabbix Server自身の状態を監視できるようにした。

#### Agent 2の設定

設定ファイル：

- `/etc/zabbix/zabbix_agent2.conf`

主な設定内容：

```ini
Server=127.0.0.1
ServerActive=127.0.0.1
Hostname=Zabbix server
```

`Server`にはパッシブチェックの接続を許可する接続元を指定する。

`ServerActive`にはアクティブチェックの接続先を指定する。

`Hostname`にはZabbix側で管理するホスト名を指定する。

#### Agent 2の起動

設定後、Agent 2を起動し、自動起動を有効にした。

```bash
sudo systemctl enable --now zabbix-agent2
```

### 11. LAMPサーバーへのZabbix Agent 2の導入

別サーバーとして構築済みのLAMPサーバーも監視できるようにするため、LAMPサーバー側にもZabbix Agent 2を導入した。

Zabbix Serverと監視対象サーバーは別の仮想マシンで動作するため、監視対象側にAgent 2を配置し、Zabbix Serverから情報を取得できる構成にする。

#### Agent 2の役割

LAMPサーバー側のAgent 2は、監視対象サーバーの状態やリソース情報を取得するために使用する。

監視サーバー側のAgent 2とは異なり、LAMPサーバー側ではZabbix Serverからの監視要求を受け付けられるよう、接続元を監視サーバーに設定する必要がある。

#### Agent 2の設定

LAMPサーバー側のAgent 2をZabbix Serverと連携させ、Zabbix Webインターフェースでは `LAMP-Server` として管理する構成にした。

Agent 2の設定では、監視サーバーを接続先として指定し、Zabbix側のホスト名とAgent側のホスト名を対応させる。

※LAMPサーバー側で実行したインストールコマンドおよび設定ファイルの個別値は、今回参照できる操作履歴に残っていないため、推測したコマンドや設定値は掲載していない。

### 12. Zabbix Getのインストール

Zabbix Agent 2から監視データを取得するため、Zabbix Getをインストールした。

実行したコマンド：

```bash
sudo dnf install zabbix-get
```

インストール後、ローカルのAgent 2に対して監視キーを問い合わせた。

```bash
sudo zabbix_get -s 127.0.0.1 -k agent.ping
```

実行結果：

```text
1
```

値が返ったことから、Zabbix GetからAgent 2への問い合わせが正常に行われることを確認した。

### 13. ファイアウォールの設定

Zabbix WebインターフェースとZabbix Serverへの通信を許可するため、ファイアウォールを設定した。

#### Webインターフェース用ポートの許可

Webインターフェースで使用する8080/tcpを永続設定に追加した。

```bash
sudo firewall-cmd --add-port=8080/tcp --permanent
```

設定を反映した。

```bash
sudo firewall-cmd --reload
```

HTTPサービスも許可した。

```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```

#### Zabbix Server用ポートの許可

Zabbix Serverが使用する10051/tcpを追加した。

```bash
sudo firewall-cmd --add-port=10051/tcp
```

この設定は`--permanent`を指定していないため、永続設定ではなく実行時の設定となる。

### 14. Zabbix Webインターフェースの初期セットアップ

NginxとPHP-FPMの設定後、WebブラウザからZabbix Webインターフェースへアクセスした。

アクセス先：

```text
http://192.168.70.2:8080/
```

初期セットアップ画面が表示されたため、画面の案内に従って初期設定を進めた。

データベース接続情報などを設定し、Zabbix Webインターフェースのセットアップを完了した。

セットアップ完了後、Zabbixにログインし、ダッシュボードが表示される状態になった。

### 15. LAMPサーバーの監視対象登録

Zabbix Webインターフェースから、別サーバーとして構築済みのLAMPサーバーを監視対象として登録した。

登録したホスト名：

- `LAMP-Server`

監視対象の登録後、Zabbix ServerのログにLAMP-Serverのインターフェースが利用可能になったことを示す記録が出力された。

これにより、監視サーバーとは別のLAMPサーバーをZabbixの監視対象として管理する構成にした。

### 16. サービスの起動状態と待ち受けポート

構築した各サービスが動作するよう、起動状態と自動起動設定を確認した。

対象サービス：

- Zabbix Server
- Zabbix Agent 2
- Nginx
- PHP-FPM
- MariaDB

自動起動設定を確認するため、以下を実行した。

```bash
systemctl is-enabled zabbix-server zabbix-agent2 nginx php-fpm mariadb
```

すべてのサービスが`enabled`となった。

#### 待ち受けポートの確認

各サービスが使用しているポートを確認した。

```bash
ss -lntp
```

主な待ち受けポート：

| ポート | 用途 |
|---|---|
| 22/tcp | SSH |
| 80/tcp | HTTP |
| 8080/tcp | Zabbix Webインターフェース |
| 3306/tcp | MariaDB |
| 10050/tcp | Zabbix Agent 2 |
| 10051/tcp | Zabbix Server |

### 17. Webインターフェースの応答確認

NginxとPHP-FPMが連携してZabbix Webインターフェースを配信できているか確認した。

実行したコマンド：

```bash
curl -I http://127.0.0.1:8080/
```

HTTPレスポンスとして`200 OK`が返った。

これにより、監視サーバー内部からZabbix Webインターフェースへ正常にアクセスできることを確認した。

### 18. Zabbix Serverのログ確認

Zabbix Serverの起動状態や監視対象との通信状況を確認するため、ログを参照した。

実行したコマンド：

```bash
tail -n 50 /var/log/zabbix/zabbix_server.log
```

ログには、Zabbix Serverの起動やワーカーの開始、監視対象との通信に関する記録が出力されていた。

LAMP-Serverのインターフェースが利用可能になったことも記録されていた。

#### ディスク監視項目に関する問題

ログには、LAMP-Serverのディスク監視項目がUnsupportedとなる記録もあった。

対象となった監視キー：

```text
vfs.file.contents[/sys/block/sda/stat]
vfs.dev.*[sda]
```

指定された`/sys/block/sda/stat`が存在しないため、ディスク情報を取得できない状態となっていた。

監視対象サーバーの実際のディスクデバイス名と、監視キーに指定されているデバイス名が一致していない可能性がある。

この問題への対応は、追加監視設定の作業として別章に記録する。

## 学んだこと

- ZabbixはServer、Agent、Webインターフェース、データベースなどのコンポーネントが連携して監視を行うシステムであることを学んだ。
- Zabbix Serverは監視データの収集や管理を行い、Agent 2は監視対象の情報を取得する役割を持つことを理解した。
- 監視サーバー自身だけでなく、別サーバーにもAgent 2を導入することで、複数のサーバーを一元的に監視できることを学んだ。
- Zabbix WebインターフェースはNginxとPHP-FPMを組み合わせて動作させることができると学んだ。
- PHP-FPMはWebサーバーからPHP処理を受け取り、Unixソケットを使用して連携できることを学んだ。
- Zabbix ServerのデータベースにはMariaDBを使用でき、専用データベースを用意して監視情報を管理することを理解した。
- ZabbixのSQLスクリプトをインポートすることで、監視システムに必要なデータベースのテーブルを作成できることを学んだ。
- Zabbix Agent 2とZabbix Getを使用することで、監視キーの応答をコマンドラインから確認できることを学んだ。
- ファイアウォールでは、Webアクセスや監視通信に必要なポートを用途に応じて許可する必要があることを理解した。
- Zabbix Serverのログを確認することで、サービスの起動状態だけでなく、監視対象との通信状況や監視項目のエラーも把握できることを学んだ。
- 監視項目を設定する際には、監視対象サーバーの実際のデバイス名や環境に合わせて設定する必要があることを理解した。

## 参考資料

### 1. Zabbix公式資料

- Zabbix公式サイト  
  https://www.zabbix.com/

- Zabbix Documentation  
  https://www.zabbix.com/documentation/7.0/

- Zabbixダウンロード  
  https://www.zabbix.com/download

### 2. AlmaLinux公式資料

- AlmaLinux公式サイト  
  https://almalinux.org/

### 3. PHP公式資料

- PHP公式マニュアル  
  https://www.php.net/manual/

### 4. Nginx公式資料

- Nginx公式ドキュメント  
  https://nginx.org/en/docs/

### 5. MariaDB公式資料

- MariaDB公式ドキュメント  
  https://mariadb.com/docs/
