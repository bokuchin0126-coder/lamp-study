
# 11. Final Review（最終確認・総括）

## 1. 本章の目的

本章では、これまで構築してきたLAMP環境およびZabbix監視環境について、最終的な動作確認を行う。

これまでの章で構築したサービス、監視設定、サーバー間通信、ログ監視、HTTP監視、メール通知などが正常に機能しているかを確認する。

また、確認時点で発生していたエラーについても原因を調査し、必要な修正を行う。

本章では新たな監視機能の追加ではなく、既存環境の状態確認とプロジェクト全体の総括を目的とする。

---

## 2. LAMP-Serverのサービス確認

### 2.1 確認コマンド

```bash
systemctl status httpd php-fpm mysqld zabbix-agent2 --no-pager
```

### 2.2 確認結果

| サービス | 状態 | 備考 |
|---|---|---|
| Apache（httpd） | active (running) | 起動中 |
| PHP-FPM | active (running) | 起動中 |
| MySQL（mysqld） | active (running) | 起動中 |
| Zabbix Agent 2 | active (running) | 起動中 |

各サービスが稼働していることを確認した。

### 2.3 Zabbix Agent 2の状態確認

```bash
systemctl is-active httpd php-fpm mysqld zabbix-agent2
```

結果：

```text
active
active
active
active
```

Zabbix Agent 2の自動起動設定：

```bash
systemctl is-enabled zabbix-agent2
```

結果：

```text
enabled
```

Agent 2は稼働中であり、自動起動も有効であることを確認した。

---

## 3. Zabbix監視サーバーのサービス確認

### 3.1 確認コマンド

```bash
systemctl status zabbix-server nginx php-fpm mariadb zabbix-agent2 --no-pager
```

### 3.2 確認結果

| サービス | 状態 |
|---|---|
| Zabbix Server | active (running) |
| Nginx | active (running) |
| PHP-FPM | active (running) |
| MariaDB | active (running) |
| Zabbix Agent 2 | active (running) |

すべての対象サービスが正常に稼働していることを確認した。

### 3.3 自動起動設定の確認

```bash
systemctl is-active zabbix-server nginx php-fpm mariadb zabbix-agent2
```

結果：

```text
active
active
active
active
active
```

```bash
systemctl is-enabled zabbix-server nginx php-fpm mariadb zabbix-agent2
```

結果：

```text
enabled
enabled
enabled
enabled
enabled
```

すべての対象サービスについて、稼働状態と自動起動設定が正常であることを確認した。

---

## 4. サーバー間通信・ネットワーク確認

### 4.1 各サーバーのIPアドレス確認

Zabbix監視サーバー：

```bash
ip -br addr
ip route
```

確認結果：

- IPアドレス：192.168.77.2/24
- インターフェース：enp0s1
- デフォルトゲートウェイ：192.168.77.1

LAMP-Server：

```bash
ip -br addr
ip route
```

確認結果：

- IPアドレス：192.168.78.2/24
- インターフェース：enp0s1
- デフォルトゲートウェイ：192.168.78.1

### 4.2 Zabbix監視サーバー側の待受ポート確認

```bash
sudo ss -lntp | grep ':10051'
```

結果：

```text
LISTEN 0 4096 0.0.0.0:10051
LISTEN 0 4096 [::]:10051
```

Zabbix ServerがTCP 10051番ポートで待ち受けていることを確認した。

```bash
sudo ss -lntp | grep ':10050'
```

結果：

```text
LISTEN 0 4096 *:10050
```

Zabbix Agent 2もTCP 10050番ポートで待ち受けていることを確認した。

### 4.3 ファイアウォール確認

Zabbix監視サーバー：

```bash
sudo firewall-cmd --list-all
```

確認結果：

- 使用ゾーン：public
- インターフェース：enp0s1
- 許可ポート：8080/tcp、10051/tcp

LAMP-Server：

```bash
sudo firewall-cmd --list-all
```

確認結果：

- 使用ゾーン：public
- インターフェース：enp0s1
- 許可ポート：80/tcp
- Rich Rule：192.168.77.2/32からTCP 10050番ポートへの通信を許可

### 4.4 LAMP-Serverへの通信確認

Zabbix監視サーバーから実行。

```bash
ping -c 4 192.168.78.2
```

結果：

```text
4 packets transmitted, 4 received, 0% packet loss
```

ICMPによる疎通を確認した。

続いてTCP 10050番ポートを確認。

```bash
nc -zv 192.168.78.2 10050
```

結果：

```text
Ncat: Connected to 192.168.78.2:10050.
```

TCP接続に成功した。

### 4.5 Zabbix Agent 2の応答確認

```bash
zabbix_get -s 192.168.78.2 -p 10050 -k agent.ping
```

結果：

```text
1
```

Agent 2から正常な応答を取得できた。

ホスト名の確認：

```bash
zabbix_get -s 192.168.78.2 -p 10050 -k system.hostname
```

結果：

```text
localhost.localdomain
```

稼働時間の確認：

```bash
zabbix_get -s 192.168.78.2 -p 10050 -k system.uptime
```

結果：

```text
1089
```

Agent 2から各種情報を取得できることを確認した。

なお、OS側のホスト名取得結果は`localhost.localdomain`であった。一方、Agent 2の設定上のHostnameは`LAMP-Server`である。Zabbix上の監視ホスト名とOS側のホスト名取得結果は別の情報として扱う。

---

## 5. Latest data・監視データ確認

### 5.1 LAMP-Server

Zabbix Web画面のLatest dataから、LAMP-Serverの監視データを確認した。

確認対象：

- CPU
- メモリ
- ディスク
- Apache
- PHP-FPM
- MySQL
- HTTP監視
- ログ監視

各項目の最新データが取得できていることを確認した。

### 5.2 Zabbix server

Zabbix Web画面のLatest dataから、Zabbix serverの監視データを確認した。

確認対象：

- Linux基本リソース
- Nginx
- PHP-FPM
- MariaDB
- Nginx HTTP監視
- Nginxログ
- PHP-FPMログ
- MariaDBログ

Nginxのエラーログ監視で発生していた権限エラーを修正した後、該当項目のエラー表示が解消されたことを確認した。

---

## 6. ログ監視のアクセス権確認・修正

### 6.1 Zabbix serverのNginxログ

対象ファイル：

```text
/var/log/nginx/error.log
```

Zabbix Serverログから、以下のエラーを確認した。

```text
item "Zabbix server:log[/var/log/nginx/error.log]" became not supported:
Cannot open file "/var/log/nginx/error.log": [13] Permission denied
```

原因調査：

```bash
sudo namei -l /var/log/nginx/error.log
sudo getfacl -p /var/log/nginx
sudo getfacl -p /var/log/nginx/error.log
```

確認結果：

- ログディレクトリには他ユーザーの通過権限が存在していた。
- ログファイルにはZabbixユーザーの読み取り権限が存在していなかった。

Zabbixユーザーによる読み取りテスト：

```bash
sudo -u zabbix test -r /var/log/nginx/error.log \
&& echo "Nginx log readable" \
|| echo "Nginx log NOT readable"
```

修正前：

```text
Nginx log NOT readable
```

修正：

```bash
sudo setfacl -m u:zabbix:r-- /var/log/nginx/error.log
```

設定確認：

```bash
sudo getfacl -p /var/log/nginx/error.log
```

結果：

```text
user:zabbix:r--
```

修正後の読み取りテスト：

```bash
sudo -u zabbix test -r /var/log/nginx/error.log \
&& echo "Nginx log readable" \
|| echo "Nginx log NOT readable"
```

結果：

```text
Nginx log readable
```

ZabbixユーザーからNginxログを読み取れるようになったことを確認した。

### 6.2 LAMP-ServerのApacheログ

対象ファイル：

```text
/var/log/httpd/error_log
```

最初にアクセス権を確認した。

```bash
ls -l /var/log/httpd/error_log
getfacl /var/log/httpd/error_log
namei -l /var/log/httpd/error_log
```

結果：

```text
drwx------ root root httpd
                      error_log - Permission denied
```

Apacheログディレクトリがrootユーザーのみアクセス可能な状態だった。

修正：

```bash
sudo setfacl -m u:zabbix:--x /var/log/httpd
sudo setfacl -m u:zabbix:r-- /var/log/httpd/error_log
sudo setfacl -m d:u:zabbix:r-- /var/log/httpd
```

設定確認：

```bash
sudo getfacl /var/log/httpd
sudo getfacl /var/log/httpd/error_log
```

確認結果：

- ディレクトリにZabbixユーザーの通過権限を設定。
- ログファイルにZabbixユーザーの読み取り権限を設定。
- ディレクトリのデフォルトACLにもZabbixユーザーの読み取り権限を設定。

読み取りテスト：

```bash
sudo -u zabbix test -r /var/log/httpd/error_log \
&& echo "Apache log readable"
```

結果：

```text
Apache log readable
```

ZabbixユーザーからApacheログを読み取れることを確認した。

---

## 7. HTTP監視・ディスク容量確認

### 7.1 LAMP-ServerのHTTP応答

```bash
curl -I http://127.0.0.1/
```

結果：

```text
HTTP/1.1 200 OK
Server: Apache/2.4.63 (AlmaLinux) PHP/7.4.33
```

ApacheがHTTP 200を返すことを確認した。

### 7.2 Zabbix監視サーバーのHTTP応答

```bash
curl -I http://127.0.0.1/
```

結果：

```text
HTTP/1.1 200 OK
Server: nginx/1.26.3
```

NginxがHTTP 200を返すことを確認した。

### 7.3 ディスク容量確認

両サーバーで以下を実行した。

```bash
df -h
```

確認結果：

| サーバー | ルート領域 | 使用率 |
|---|---:|---:|
| LAMP-Server | 39G | 7% |
| Zabbix server | 39G | 7% |

両サーバーともルート領域の使用率は7%であり、確認時点でディスク容量に問題は見られなかった。

---

## 8. メール通知確認

Zabbix Web画面から、Gmail SMTPのMedia typeを使用してテストメールを送信した。

確認内容：

- Media type：Gmail SMTP
- テストメールの送信先：設定済みのGmailアドレス
- Subject：Test subject
- Message：This is the test message from Zabbix

Zabbix画面に以下の成功表示が出た。

```text
Media type test successful.
```

さらに、Gmailの受信トレイでテストメールを受信したことを確認した。

これにより、ZabbixからSMTPを利用したメール送信が正常に行えることを確認した。

---

## 9. ログ・エラーの確認と評価

### 9.1 Zabbix Serverログ

確認コマンド：

```bash
sudo tail -n 50 /var/log/zabbix/zabbix_server.log
```

```bash
sudo grep -iE 'error|failed|cannot|timeout' /var/log/zabbix/zabbix_server.log | tail -n 30
```

確認された主な内容：

- Agentとの通信が一時的に失敗した記録
- Nginxログのアクセス権限エラー
- Alert managerなどの内部プロセスに関する過去のメッセージ

今回の確認時にもAgent通信の一時的なエラーが記録されていたが、その後、接続復旧を示すメッセージが確認できた。

```text
resuming Zabbix agent checks on host "Zabbix server": connection restored
```

LAMP-Serverについても、一時的にインターフェースが利用不可となった後、利用可能に戻った記録が確認できた。

```text
enabling Zabbix agent checks on host "LAMP-Server": interface became available
resuming Zabbix agent checks on host "LAMP-Server": connection restored
```

そのため、今回のログに記録された通信エラーは、継続的な通信断ではなく、一時的な接続失敗と復旧が発生したものとして扱う。

### 9.2 任意プロセスに関するメッセージ

確認コマンド：

```bash
sudo grep -E '^[[:space:]]*Start(Connectors|IPMIPollers|JavaPollers|ReportWriters|VMwareCollectors)=' /etc/zabbix/zabbix_server.conf
```

該当する設定行は表示されなかった。

Connector、IPMI、Java、Report writer、VMware collectorなどのプロセスに関するメッセージについては、今回利用していない機能に関連するものと考えられる。

今回の監視構成で必要な機能の稼働に問題が確認されなかったため、追加設定は行わず、今回の対応対象から除外した。

### 9.3 Apache・MySQLログ

LAMP-Serverで確認したログ：

```bash
sudo tail -n 30 /var/log/httpd/error_log
sudo tail -n 30 /var/log/mysqld.log
```

Apacheログでは、ServerName未設定に関する警告やHTTP/2に関する警告が確認された。

MySQLログでは、自己署名CA証明書に関するWarningが確認された。

いずれも今回の確認時点でサービス停止やHTTP応答失敗を示すものではなく、サービス自体は稼働していた。

---

## 10. 総合評価

今回の最終確認により、以下の項目について正常に動作していることを確認した。

| 確認項目 | 結果 |
|---|---|
| LAMP-Server主要サービス | 起動確認 |
| Zabbix監視サーバー主要サービス | 起動確認 |
| Zabbix Agent 2 | 起動・応答確認 |
| サーバー間ICMP通信 | 成功 |
| TCP 10050番ポート接続 | 成功 |
| Agent 2による情報取得 | 成功 |
| HTTP監視対象の応答 | HTTP 200 |
| ディスク容量 | 問題なし |
| Apacheログアクセス権 | 修正・読み取り確認 |
| Nginxログアクセス権 | 修正・読み取り確認 |
| Zabbix Latest data | 確認済み |
| Gmail SMTPテスト | 成功・受信確認 |

今回の確認で見つかったNginxおよびApacheのログアクセス権限問題については、ACLの設定によって解消した。

また、メール通知についてもテストメールの送信と受信を確認した。

Zabbix Serverログに記録された一時的なAgent通信エラーや、今回利用していない任意プロセスに関するメッセージについては、現時点で監視機能全体を停止させる問題とは判断していない。

以上より、今回構築したLAMP環境とZabbix監視環境について、主要サービス、サーバー間通信、監視データ取得、HTTP監視、ログ監視、メール通知の基本動作を確認できた。

---

## 11. プロジェクト総括

本プロジェクトでは、LAMP環境の構築から始め、WordPressの導入、動作確認、Zabbix監視環境の構築、監視項目の追加、ネットワーク設定の自動化、ログ監視、HTTP監視、メール通知まで実施した。

特に、標準のLinux監視テンプレートだけでは把握できないApache、PHP-FPM、MySQL、Nginx、MariaDBなどのサービス状態を監視対象に追加し、HTTP応答やログの異常も検知できる構成に拡張した。

また、実際にサービス停止・復旧やテストログの投入を行い、ProblemとResolvedの発生、メール通知の送受信を確認した。

ネットワーク環境のIPアドレス変更に対しては、Agent 2の接続先設定とファイアウォール設定を更新するスクリプトを作成し、設定変更作業の自動化にも取り組んだ。

今回のプロジェクトを通じて、Linuxサーバーの構築・運用だけでなく、監視設定、ログ調査、アクセス権限管理、ネットワークトラブルシューティング、シェルスクリプトによる作業自動化についても学習できた。

以上をもって、本プロジェクトの構築および基本的な監視動作の確認を完了とする。

## 参考資料

1. Zabbix公式資料

   - Zabbix 7.0 Documentation
     https://www.zabbix.com/documentation/7.0/en/manual

   - Zabbix agent
     https://www.zabbix.com/documentation/7.0/en/manual/config/items/itemtypes/zabbix_agent

   - Active checks
     https://www.zabbix.com/documentation/7.0/en/manual/appendix/items/activepassive

   - Web monitoring
     https://www.zabbix.com/documentation/7.0/en/manual/web_monitoring

   - Log file monitoring
     https://www.zabbix.com/documentation/7.0/en/manual/config/items/itemtypes/zabbix_agent/log_items

   - Media types
     https://www.zabbix.com/documentation/7.0/en/manual/config/notifications/media

   - Trigger actions
     https://www.zabbix.com/documentation/7.0/en/manual/config/notifications/action

   - Problem and recovery events
     https://www.zabbix.com/documentation/7.0/en/manual/config/events

2. systemd関連資料

   - systemd.unit
     https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html

   - systemctl
     https://www.freedesktop.org/software/systemd/man/latest/systemctl.html

3. AlmaLinux・firewalld関連資料

   - AlmaLinux公式サイト
     https://almalinux.org/

   - firewalld公式ドキュメント
     https://firewalld.org/documentation/

   - firewalld Rich Language
     https://firewalld.org/documentation/man-pages/firewalld.richlanguage.html

4. Linux・ACL関連資料

   - Access Control Lists (ACL)
     https://man7.org/linux/man-pages/man5/acl.5.html

   - setfacl
     https://www.man7.org/linux/man-pages/man1/setfacl.1.html

5. Googleアカウント関連資料

   - Google Account Help
     https://support.google.com/accounts/

   - App passwords
     https://support.google.com/accounts/answer/185833