# 10d. Monitoring Expansion and Notification Configuration

## 目的

10cで構築したZabbix 7.0の監視環境に対し、サービス状態監視からさらに監視機能を拡張する。

サービスが起動しているかどうかだけでなく、WebサイトのHTTP応答や各サービスのログを監視できるようにする。

また、Gmail SMTPを利用したメール通知を設定し、障害発生時と復旧時に通知が送信されることを確認する。

今回の作業では、LAMP-Serverに構築したWordPressのHTTP監視とログ監視に加え、Zabbix監視サーバー自身のNginx・PHP-FPM・MariaDBについてもログ監視を追加する。

## 作業内容

- WordPressのHTTP監視設定
- HTTP監視用Triggerの追加
- Apacheエラーログの確認とログ監視設定
- MySQLエラーログの確認とログ監視設定
- ログファイルのアクセス権限設定
- Gmail SMTPによるメール通知設定
- Adminユーザーのメール通知設定
- Trigger Actionsの設定
- テストメールの送信確認
- Apache停止による障害通知テスト
- WordPress HTTP監視による障害通知テスト
- サービス復旧時のResolved通知テスト
- Zabbix監視サーバーのNginx HTTP監視
- Zabbix監視サーバーのNginx・PHP-FPM・MariaDBログ監視
- ログファイルのアクセス権限設定
- ログ監視用Triggerの追加
- テストログによるログ監視の動作確認

## 確認・調査した内容

### 1. WordPressのHTTP監視設定

#### 1.1 Web scenarioの作成

10cで設定したApacheのサービス状態監視に加え、WordPressのWebサイト自体が正常に応答するか確認するため、ZabbixのWeb monitoring機能を使用してWeb scenarioを設定した。

設定したWeb scenarioは次のとおり。

| 設定項目 | 設定内容 |
|---|---|
| Name | WordPress HTTP Monitoring |
| Step | WordPress Homepage |

サービス状態監視ではApacheが起動しているかどうかを確認できるが、Webサイト自体が正常に応答しているかまでは判断できない。

そのため、HTTP監視を追加することで、WordPressのトップページへのアクセスが正常に行えるか確認する構成とした。

#### 1.2 HTTP監視結果の確認

Web scenarioの実行結果を確認した。

| 確認項目 | 結果 |
|---|---|
| Web scenario | WordPress HTTP Monitoring |
| HTTP response code | 200 |
| Response time | 2.74 ms |
| Failed step | 0 |

HTTPステータスコード200が返され、Webサイトが正常に応答していることを確認した。

#### 1.3 HTTP監視用Triggerの追加

Web scenarioの失敗を検知するため、次のTriggerを追加した。

| 設定項目 | 設定内容 |
|---|---|
| Name | WordPress HTTP Check Failed |
| Severity | High |
| Host | LAMP-Server |

Triggerの条件式は次のとおり。

```text
last(/LAMP-Server/web.test.fail[WordPress HTTP Monitoring])<>0
```

条件式の意味は次のとおり。

- `web.test.fail`：Web scenarioの失敗ステップ数を取得する。
- `WordPress HTTP Monitoring`：対象となるWeb scenarioを指定する。
- `last()`：最新の取得値を参照する。
- `<>0`：失敗ステップ数が0以外であることを判定する。

WordPressのHTTP監視で失敗が発生した場合に、問題イベントを生成する設定とした。

### 2. LAMPサーバーのログ監視設定

#### 2.1 Apacheログファイルの確認

LAMPサーバー上でApacheのログファイルが保存されているディレクトリを確認した。

```bash
sudo ls -lh /var/log/httpd/
```

確認したログファイルは次のとおり。

| ログファイル | 用途 |
|---|---|
| error_log | Apacheのエラーログ |
| access_log | Apacheのアクセスログ |
| yuto_error.log | 個別サイトのエラーログ |
| yuto2_error.log | 個別サイトのエラーログ |

続いて、Apacheのエラーログの最新20行を確認した。

```bash
sudo tail -n 20 /var/log/httpd/error_log
```

ログにはApacheの起動・停止に関する記録や、mod_http2とpreforkに関する警告などが出力されていた。

確認した主な内容は次のとおり。

- ApacheのGraceful Shutdownに関する記録
- mod_http2とpreforkの組み合わせに関する警告

これにより、サービス状態だけでなく、ログからもApache内部の状態を調査できることを確認した。

#### 2.2 Apache Error Logの監視Item

ApacheのエラーログをZabbixで取得するため、ログ監視用Itemを作成した。

| 設定項目 | 設定内容 |
|---|---|
| Name | Apache Error Log |
| Type | Zabbix agent (active) |
| Key | `log[/var/log/httpd/error_log]` |
| Type of information | Log |
| Update interval | 1s |

Zabbix AgentのActive checksを利用してログファイルの内容を取得する構成とした。

#### 2.3 MySQLログファイルの確認

MySQLについても、ログファイルの保存場所を確認した。

対象ファイルは次のとおり。

```text
/var/log/mysqld.log
```

ログファイルの内容を確認し、MySQLの起動情報や証明書に関する警告などを調査した。

#### 2.4 MySQLログファイルのアクセス権限設定

Zabbix AgentからMySQLのログファイルを読み取れるようにするため、アクセス権限を確認した。

当初、`setfacl` コマンドがインストールされておらず、実行できなかった。

そのため、ACLを利用できるようにパッケージをインストールした。

```bash
sudo dnf install -y acl
```

続いて、Zabbixユーザーにログファイルの読み取り権限を付与した。

```bash
sudo setfacl -m u:zabbix:r-- /var/log/mysqld.log
```

読み取り権限の確認には次のコマンドを使用した。

```bash
sudo -u zabbix test -r /var/log/mysqld.log && echo "READ OK"
```

実行結果：

```text
READ OK
```

これにより、ZabbixユーザーがMySQLのログファイルを読み取れることを確認した。

#### 2.5 MySQL Error Logの監視Item

MySQLのエラーログについても、Zabbixのログ監視Itemを作成した。

| 設定項目 | 設定内容 |
|---|---|
| Name | MySQL Error Log |
| Type | Zabbix agent (active) |
| Key | `log[/var/log/mysqld.log]` |
| Type of information | Log |
| Update interval | 1s |
| Status | Enabled |

作成後、Latest dataからログの取得状況を確認した。

テスト用のログ行が履歴に表示されることを確認し、ログ監視が動作することを確認した。

### 3. Gmail SMTPによるメール通知設定

#### 3.1 Gmail側の準備

Zabbixから障害通知をメールで送信できるようにするため、Gmail SMTPを利用する構成とした。

Gmail側では2段階認証を有効にし、アプリパスワードを発行した。

Zabbix側では通常のGmailログインパスワードではなく、発行したアプリパスワードを使用する。

#### 3.2 Zabbix Media typeの設定

Zabbix Web画面のAlertsからMedia typesを開き、Gmail SMTPを設定した。

| 設定項目 | 設定内容 |
|---|---|
| Media type | Email |
| Email provider | Gmail |
| SMTP authentication | Gmailアカウント認証 |
| SMTP password | Gmailアプリパスワード |
| Message format | HTML |
| Status | Enabled |

アプリパスワードは認証情報であるため、記録ファイルには実際の値を記載しない。

#### 3.3 テストメールの送信

Media typeのテスト機能を使用してメール送信を確認した。

テストメールがGmailの受信トレイに届くことを確認した。

受信したメールの件名：

```text
Test subject
```

本文：

```text
This is the test message from Zabbix
```

これにより、ZabbixからGmail SMTPを経由したメール送信が正常に行えることを確認した。

### 4. Adminユーザーのメール通知設定

#### 4.1 ユーザー設定

Zabbix Web画面のUsersからAdminユーザーを開き、メール通知を受け取るためのMedia設定を行った。

Adminユーザーは次のユーザーグループに所属している。

```text
Internal
Zabbix administrators
```

#### 4.2 Mediaの追加

AdminユーザーのMediaタブからメール通知用のMediaを追加した。

| 設定項目 | 設定内容 |
|---|---|
| Type | Email |
| Send to | 受信先Gmailアドレス |
| When active | 1-7, 00:00-24:00 |
| Use if severity | Highを含む対象Severity |
| Status | Enabled |

これにより、Adminユーザーが対象となる障害通知をメールで受信できる構成とした。

### 5. Trigger Actionsの設定

#### 5.1 Trigger Actionsの確認

障害発生時にメールを送信するため、AlertsのTrigger actionsを確認した。

使用したアクションは次のとおり。

```text
Report problems to Zabbix administrators
```

このアクションは、Zabbix administratorsグループに対して通知を送信する設定となっていた。

#### 5.2 通知操作の確認

Trigger ActionsのOperationsを確認し、障害発生時にユーザーグループへメールを送信する設定を確認した。

| 設定項目 | 設定内容 |
|---|---|
| Action | Report problems to Zabbix administrators |
| Operation | Send message to user groups |
| User group | Zabbix administrators |
| Media | All media |
| Status | Enabled |

AdminユーザーがZabbix administratorsグループに所属しており、メールMediaも有効になっていることを確認した。

#### 5.3 通知が届かない問題の調査

Apacheを停止して障害を発生させた際、Zabbix Problemsには障害が表示されたが、Gmailには通知が届かなかった。

そのため、次の設定を再確認した。

- Gmail SMTPの設定
- AdminユーザーのMedia設定
- Adminユーザーの所属グループ
- Trigger Actionsの有効状態
- 障害通知のOperations

設定を見直した後、再度障害テストを実施した。

### 6. 障害検知・メール通知・復旧通知テスト

#### 6.1 Apache停止による障害検知

LAMPサーバー上でApacheを意図的に停止した。

```bash
sudo systemctl stop httpd
```

Zabbix Problems画面で次の問題イベントが生成されることを確認した。

```text
Apache service is not running
```

SeverityはHighとなり、Apacheの停止が問題として検知された。

#### 6.2 WordPress HTTP監視の障害検知

Apacheの停止によってWordPressのHTTP応答も失敗する状態となった。

Zabbix Problems画面で次の問題イベントが生成された。

```text
WordPress HTTP Check Failed
```

SeverityはHighとなり、HTTP監視によってWebサイトの異常も検知できることを確認した。

#### 6.3 Gmailへの障害通知確認

障害発生後、Gmailの受信トレイを確認した。

次の2件の通知メールが届いたことを確認した。

```text
Problem: Apache service is not running
```

```text
Problem: WordPress HTTP Check Failed
```

これにより、Apacheのサービス停止とWordPressのHTTP監視失敗の両方について、障害通知が正常に送信されることを確認した。

#### 6.4 Apacheの復旧

障害テスト後、LAMPサーバー上でApacheを起動した。

```bash
sudo systemctl start httpd
```

Apacheが正常に起動したことを確認した。

#### 6.5 復旧通知の確認

Apacheの再起動後、Zabbixが次の監視データを取得するまで待機した。

その後、Problems画面で対象の問題イベントがRESOLVEDになることを確認した。

Gmailにも復旧通知が届いた。

実際の受信メールでは、復旧までの経過時間も件名に表示されていた。

- Apache：約1分30秒
- WordPress HTTP：約2分00秒

これにより、障害発生時だけでなく、復旧時にもメール通知が送信されることを確認した。

### 7. Zabbix監視サーバーのHTTP監視設定

#### 7.1 NginxのHTTP応答確認

Zabbix監視サーバー上で稼働しているNginxについて、サービス状態だけでなくHTTPリクエストへの応答も確認した。

Nginxの設定から待ち受けポートを確認した。

```bash
sudo nginx -T 2>/dev/null | grep -E 'listen|server_name'
```

続いて、ローカルホストに対してHTTPリクエストを実行した。

```bash
curl -I -m 5 http://127.0.0.1/
```

実行結果：

```text
HTTP/1.1 200 OK
Server: nginx/1.26.3
```

HTTPステータスコード200が返され、Nginxが正常に応答することを確認した。

#### 7.2 Web scenarioの作成

NginxのHTTP応答を定期的に確認するため、Web scenarioを作成した。

| 設定項目 | 設定内容 |
|---|---|
| Name | Nginx HTTP Check |
| Step | Nginx HTTP response |
| URL | `http://127.0.0.1/` |
| Timeout | 5s |
| Required status codes | 200 |
| Update interval | 30s |
| Attempts | 3 |

#### 7.3 HTTP監視結果の確認

Web scenarioの実行結果を確認した。

HTTPステータスコード200が返され、Failed stepが0であることを確認した。

これにより、Zabbix監視サーバー自身のNginxに対するHTTP監視が正常に動作することを確認した。

#### 7.4 HTTP監視用Triggerの追加

Web scenarioの失敗を検知するため、次のTriggerを追加した。

| 設定項目 | 設定内容 |
|---|---|
| Name | Nginx HTTP check failed |
| Host | Zabbix server |
| Severity | 設定したSeverity |

条件式：

```text
last(/Zabbix server/web.test.fail[Nginx HTTP Check])<>0
```

HTTP監視が失敗した場合に問題イベントを生成する設定とした。

### 8. Zabbix監視サーバーのログ監視設定

#### 8.1 ログファイルの保存先確認

Zabbix監視サーバー上で、Nginx・PHP-FPM・MariaDBのログファイルの保存先を調査した。

Nginx：

```bash
sudo nginx -T 2>/dev/null | grep -E 'error_log|access_log'
```

PHP-FPM：

```bash
sudo grep -R -E '^[[:space:]]*(error_log|slowlog|access.log)' /etc/php-fpm.conf /etc/php-fpm.d/ 2>/dev/null
```

MariaDB：

```bash
sudo mariadb -NBe "SHOW VARIABLES LIKE 'log_error';"
```

確認したログファイルは次のとおり。

| サービス | ログファイル |
|---|---|
| Nginx | `/var/log/nginx/error.log` |
| PHP-FPM | `/var/log/php-fpm/error.log` |
| MariaDB | `/var/log/mariadb/mariadb.log` |

#### 8.2 ログファイルのアクセス権限設定

Zabbix Agentからログファイルを取得できるようにするため、Zabbixユーザーの読み取り権限を確認した。

最初の確認では、Nginxのログファイルは読み取り可能だったが、PHP-FPMとMariaDBでは読み取り権限が不足していた。

原因を調査したところ、ログファイル自体だけでなく、親ディレクトリの通過権限も必要であることが分かった。

また、最初はsetfaclコマンドがインストールされていなかったため、ACLパッケージをインストールした。

```bash
sudo dnf install -y acl
```

#### 8.3 親ディレクトリの通過権限設定

PHP-FPMとMariaDBのログディレクトリに対して、Zabbixユーザーの通過権限を付与した。

```bash
sudo setfacl -m u:zabbix:--x /var/log/php-fpm
sudo setfacl -m u:zabbix:--x /var/log/mariadb
```

`--x` はディレクトリを通過するための権限であり、ディレクトリ内のファイル一覧を取得する権限や書き込み権限は付与しない。

#### 8.4 ログファイルの読み取り権限設定

各ログファイルに対して、Zabbixユーザーの読み取り権限を付与した。

```bash
sudo setfacl -m u:zabbix:r-- /var/log/nginx/error.log
sudo setfacl -m u:zabbix:r-- /var/log/php-fpm/error.log
sudo setfacl -m u:zabbix:r-- /var/log/mariadb/mariadb.log
```

`r--` はファイルの読み取りのみを許可する設定である。

#### 8.5 読み取り権限の確認

Zabbixユーザーとして各ログファイルを読み取れるか確認した。

```bash
sudo -u zabbix test -r /var/log/nginx/error.log && echo "Nginx READ OK" || echo "Nginx READ NG"

sudo -u zabbix test -r /var/log/php-fpm/error.log && echo "PHP-FPM READ OK" || echo "PHP-FPM READ NG"

sudo -u zabbix test -r /var/log/mariadb/mariadb.log && echo "MariaDB READ OK" || echo "MariaDB READ NG"
```

設定後、3つすべてのログファイルについてREAD OKとなることを確認した。

これにより、Zabbixユーザーが対象ログファイルを読み取れる状態になった。

#### 8.6 Nginx Error Logの監視Item

Nginxのエラーログを取得するため、次のItemを作成した。

| 設定項目 | 設定内容 |
|---|---|
| Name | Nginx error log |
| Type | Zabbix agent (active) |
| Key | `log[/var/log/nginx/error.log]` |
| Type of information | Log |
| History | 7d |

#### 8.7 PHP-FPM Error Logの監視Item

PHP-FPMのエラーログを取得するため、次のItemを作成した。

| 設定項目 | 設定内容 |
|---|---|
| Name | PHP-FPM error log |
| Type | Zabbix agent (active) |
| Key | `log[/var/log/php-fpm/error.log]` |
| Type of information | Log |
| History | 7d |

#### 8.8 MariaDB Error Logの監視Item

MariaDBのエラーログを取得するため、次のItemを作成した。

| 設定項目 | 設定内容 |
|---|---|
| Name | MariaDB error log |
| Type | Zabbix agent (active) |
| Key | `log[/var/log/mariadb/mariadb.log]` |
| Type of information | Log |
| History | 7d |

3つのログ監視Itemを作成後、Latest dataからログ情報が取得されていることを確認した。

### 9. ログ監視用Triggerの追加

#### 9.1 Nginxログ監視Trigger

Nginxのログにerrorという文字列が含まれる行が記録された場合に検知するTriggerを追加した。

| 設定項目 | 設定内容 |
|---|---|
| Name | Nginx error log detected |
| Severity | Warning |
| Status | Enabled |

条件式：

```text
find(/Zabbix server/log[/var/log/nginx/error.log],,"like","error")=1
```

#### 9.2 PHP-FPMログ監視Trigger

PHP-FPMのログにerrorという文字列が含まれる行が記録された場合に検知するTriggerを追加した。

| 設定項目 | 設定内容 |
|---|---|
| Name | PHP-FPM error log detected |
| Severity | Warning |
| Status | Enabled |

条件式：

```text
find(/Zabbix server/log[/var/log/php-fpm/error.log],,"like","error")=1
```

#### 9.3 MariaDBログ監視Trigger

MariaDBのログにERRORという文字列が含まれる行が記録された場合に検知するTriggerを追加した。

| 設定項目 | 設定内容 |
|---|---|
| Name | MariaDB error log detected |
| Severity | Warning |
| Status | Enabled |

条件式：

```text
find(/Zabbix server/log[/var/log/mariadb/mariadb.log],,"like","ERROR")=1
```

MariaDBについては、実際のテストログに `[ERROR]` と大文字で記録されていたため、検知条件も大文字のERRORに合わせた。

### 10. ログ監視の動作確認

#### 10.1 Latest dataによるログ取得確認

作成した3つのログ監視Itemについて、ZabbixのLatest data画面から取得状況を確認した。

確認したItem：

- Nginx error log
- PHP-FPM error log
- MariaDB error log

3つのItemがLatest dataに表示され、ログの内容が取得できることを確認した。

#### 10.2 Nginxログの検知テスト

Nginxのサービスを停止せず、テスト用のログ行を追加した。

```bash
echo "$(date '+%Y/%m/%d %H:%M:%S') [error] ZABBIX_LOG_TEST_NGINX" | sudo tee -a /var/log/nginx/error.log
```

実行後、Latest dataにテスト文字列が表示されることを確認した。

さらに、Problems画面に次の問題イベントが生成された。

```text
Nginx error log detected
```

SeverityはWarningとなり、ログの取得からTriggerによる検知まで正常に動作することを確認した。

#### 10.3 PHP-FPMログの検知テスト

PHP-FPMのサービスを停止せず、テスト用のログ行を追加した。

```bash
echo "$(date '+%Y/%m/%d %H:%M:%S') [error] ZABBIX_LOG_TEST_PHPFPM" | sudo tee -a /var/log/php-fpm/error.log
```

実行後、Latest dataにテスト文字列が表示されることを確認した。

Problems画面にも次の問題イベントが生成された。

```text
PHP-FPM error log detected
```

SeverityはWarningとなり、PHP-FPMのログ監視が正常に動作することを確認した。

#### 10.4 MariaDBログの検知テスト

MariaDBはZabbix監視サーバーのデータベースとして稼働しているため、サービスの停止は行わず、ログファイルにテスト用の行を追加した。

```bash
echo "$(date '+%Y/%m/%d %H:%M:%S') [ERROR] ZABBIX_LOG_TEST_MARIADB" | sudo tee -a /var/log/mariadb/mariadb.log
```

実行後、Latest dataにテスト文字列が表示されることを確認した。

当初、MariaDBのTriggerは小文字の `error` を検索していたため、テストログの `[ERROR]` と一致せず、障害イベントが生成されなかった。

その後、実際のログ表記に合わせて条件式を修正した。

修正後の条件式：

```text
find(/Zabbix server/log[/var/log/mariadb/mariadb.log],,"like","ERROR")=1
```

修正後、Problems画面に次の問題イベントが表示されることを確認した。

```text
MariaDB error log detected
```

SeverityはWarningとなり、MariaDBのログ監視も正常に動作することを確認した。

#### 10.5 ログ監視のテスト結果

| 監視対象 | ログ取得 | Trigger検知 | 結果 |
|---|---|---|---|
| Nginx | 成功 | Warning | 成功 |
| PHP-FPM | 成功 | Warning | 成功 |
| MariaDB | 成功 | Warning | 成功 |

これにより、Zabbix監視サーバー上の3サービスについて、ログ取得とエラー検知が正常に動作することを確認した。

今回のテストでは各サービスを停止せず、ログファイルにテスト用の行を追加する方法を使用した。

## 学んだこと

- ZabbixのWeb monitoringを利用することで、サービスの起動状態だけでなく、WebサイトがHTTPリクエストに正常に応答するか確認できることを学んだ。
- HTTPステータスコード200は正常な応答を示し、Web scenarioの実行結果からWebサイトの状態を確認できることを学んだ。
- `web.test.fail` を使用することで、Web scenarioの失敗ステップ数を取得し、HTTP監視の異常をTriggerで検知できることを学んだ。
- Zabbixのログ監視では、Zabbix agent (active)を使用してログファイルの内容を取得できることを学んだ。
- ログファイルの読み取り権限が不足している場合、ACLを使用してZabbixユーザーに必要な権限を付与できることを学んだ。
- `sudo -u zabbix test -r` を使用することで、Zabbixユーザーの立場からログファイルの読み取り可否を確認できることを学んだ。
- Linuxではファイル自体の読み取り権限だけでなく、親ディレクトリを通過するための権限も必要になることを学んだ。
- ログ監視では、実際のログに出力される文字列とTriggerの検索条件を一致させる必要があることを学んだ。
- ログ監視の動作確認では、サービスを停止しなくても、テスト用のログ行を追加することで取得と検知を確認できることを学んだ。
- MariaDBのように監視基盤自身が利用するサービスについては、停止テストによる影響を考慮し、安全な検証方法を選ぶ必要があることを学んだ。
- Gmail SMTPを使用する場合、Googleアカウントのアプリパスワードを利用してZabbixからメールを送信できることを学んだ。
- ZabbixのMedia typeだけでなく、ユーザー側のMediaとTrigger Actionsの両方が正しく設定されていなければ、障害通知が届かないことを学んだ。
- Zabbixでは、障害発生時のProblem通知だけでなく、障害が解消された際のResolved通知も送信できることを学んだ。

## 今後の課題

今回の作業では、10cで構築したサービス状態監視を基礎として、HTTP監視、ログ監視、メール通知機能まで拡張した。

今後は、次の項目について追加・確認を進める。

- 既存Linux監視テンプレートのUnsupported Itemの修正
- ディスク構成に合わせたファイルシステム監視の調整
- PHP-FPMの実行状態や応答状況の詳細な監視
- MySQLの接続状態や応答性能の監視
- ログ監視の検知条件の詳細化と誤検知の確認
- ダッシュボードとグラフの整理
- 監視対象や障害通知の運用方法の整理

これらは今後の監視機能改善・運用準備として実施する。

## 参考資料

1. Zabbix公式資料

   - Zabbix 7.0 Documentation
     https://www.zabbix.com/documentation/7.0/en/manual

   - Web monitoring
     https://www.zabbix.com/documentation/7.0/en/manual/web_monitoring

   - Zabbix agent
     https://www.zabbix.com/documentation/7.0/en/manual/config/items/itemtypes/zabbix_agent

   - Active checks
     https://www.zabbix.com/documentation/7.0/en/manual/appendix/items/activepassive

   - Log file monitoring
     https://www.zabbix.com/documentation/7.0/en/manual/config/items/itemtypes/zabbix_agent/log_items

   - Media types
     https://www.zabbix.com/documentation/7.0/en/manual/config/notifications/media

   - User media
     https://www.zabbix.com/documentation/7.0/en/manual/config/users_and_usergroups/user

   - Trigger actions
     https://www.zabbix.com/documentation/7.0/en/manual/config/notifications/action

   - Trigger
     https://www.zabbix.com/documentation/7.0/en/manual/config/triggers

   - Problem and recovery events
     https://www.zabbix.com/documentation/7.0/en/manual/config/events

2. systemd関連資料

   - systemctl
     https://www.freedesktop.org/software/systemd/man/latest/systemctl.html

3. Linux・ACL関連資料

   - Access Control Lists (ACL)
     https://man7.org/linux/man-pages/man5/acl.5.html

   - setfacl
     https://www.man7.org/linux/man-pages/man1/setfacl.1.html

4. Googleアカウント関連資料

   - Google Account Help
     https://support.google.com/accounts/

   - App passwords
     https://support.google.com/accounts/answer/185833