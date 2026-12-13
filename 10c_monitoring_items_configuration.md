# 10c. Monitoring Items Configuration

## 目的

Zabbix 7.0を使用して構築したLAMP監視環境に対し、各サーバーで稼働する主要サービスの状態を監視できるようにする。

既存のLinux監視テンプレートによる基本的なリソース監視に加えて、Apache、PHP-FPM、MySQL、Nginx、MariaDBのサービス状態を個別に取得するItemと、異常を検知するTriggerを追加する。

また、Apacheを意図的に停止・再起動し、障害検知から復旧検知までの動作を確認する。

## 作業内容

- 既存の監視ItemとTriggerの確認
- LAMPサーバーのサービス監視Itemの追加
- LAMPサーバーのサービス監視Triggerの追加
- Zabbix監視サーバーのサービス監視Itemの追加
- Zabbix監視サーバーのサービス監視Triggerの追加
- Apacheの意図的停止による障害検知テスト
- Apacheの再起動による復旧検知テスト
- 追加した監視項目の状態確認

## 確認・調査した内容

### 1. 既存の監視設定の確認

Zabbix Web画面から、監視対象ホストに登録されているItem、Trigger、Discovery rulesを確認した。

LAMPサーバーにはLinux監視テンプレートが適用されており、CPU、メモリ、ファイルシステムなどの基本的な情報を取得する設定が存在していた。

また、既存の監視項目にはディスクデバイス名 `sda` を参照しているものがあり、Unsupportedとなっている項目が残っていた。

この問題については、実際のディスク構成を確認したうえで、別途修正する必要がある。

### 2. 監視対象サーバーとサービスの整理

今回、サービス状態の監視対象を次のように整理した。

| 監視対象ホスト | IPアドレス | 監視対象サービス |
|---|---|---|
| LAMP-Server | 192.168.70.3 | Apache |
| LAMP-Server | 192.168.70.3 | PHP-FPM |
| LAMP-Server | 192.168.70.3 | MySQL |
| Zabbix server | 127.0.0.1 | Nginx |
| Zabbix server | 127.0.0.1 | MariaDB |

LAMPサーバーは別の仮想マシンであるため、Zabbix Agentへの接続にはLAMPサーバーのIPアドレスを使用する。

一方、Zabbix監視サーバーは自身のAgentに接続するため、ループバックアドレスである `127.0.0.1` を使用する。

Zabbix Agentの標準的な接続ポートはTCP 10050である。

### 3. Itemの追加

Zabbix Web画面の対象ホストからItemを作成した。

今回追加したItemは、systemdで管理されている各サービスの稼働状態を取得する。

#### 3.1 共通設定

| 設定項目 | 設定内容 | 説明 |
|---|---|---|
| Name | 各サービスの名前 | Web画面に表示する監視項目名 |
| Type | Zabbix agent | Zabbix Agent経由で情報を取得する |
| Key | systemd.unit.info[...] | systemdサービスの情報を取得するキー |
| Type of information | Text | 文字列として取得する |
| Update interval | 30s | 30秒ごとに値を取得する |
| History | 7d | 取得した履歴を7日間保存する |
| Tags | component / service | 監視項目を分類するためのタグ |

#### 3.2 LAMPサーバーの監視Item

**① Apache service state**

| 設定項目 | 設定値 |
|---|---|
| Name | Apache service state |
| Type | Zabbix agent |
| Key | `systemd.unit.info[httpd.service,ActiveState]` |
| Host interface | 192.168.70.3:10050 |
| Update interval | 30s |
| Tags | component: application |
| Tags | service: apache |

Apacheのサービスである `httpd.service` のActiveStateを取得する。

**② PHP-FPM service state**

| 設定項目 | 設定値 |
|---|---|
| Name | PHP-FPM service state |
| Type | Zabbix agent |
| Key | `systemd.unit.info[php-fpm.service,ActiveState]` |
| Host interface | 192.168.70.3:10050 |
| Update interval | 30s |
| Tags | component: application |
| Tags | service: php-fpm |

PHP-FPMのサービス状態を取得する。

**③ MySQL service state**

| 設定項目 | 設定値 |
|---|---|
| Name | MySQL service state |
| Type | Zabbix agent |
| Key | `systemd.unit.info[mysqld.service,ActiveState]` |
| Host interface | 192.168.70.3:10050 |
| Update interval | 30s |
| Tags | component: application |
| Tags | service: mysql |

MySQLのサービス状態を取得する。

#### 3.3 Zabbix監視サーバーの監視Item

**④ Nginx service state**

| 設定項目 | 設定値 |
|---|---|
| Name | Nginx service state |
| Type | Zabbix agent |
| Key | `systemd.unit.info[nginx.service,ActiveState]` |
| Host interface | 127.0.0.1:10050 |
| Update interval | 30s |
| Tags | component: application |
| Tags | service: nginx |

Zabbix Web画面へのアクセスを提供するNginxのサービス状態を取得する。

**⑤ MariaDB service state**

| 設定項目 | 設定値 |
|---|---|
| Name | MariaDB service state |
| Type | Zabbix agent |
| Key | `systemd.unit.info[mariadb.service,ActiveState]` |
| Host interface | 127.0.0.1:10050 |
| Update interval | 30s |
| Tags | component: application |
| Tags | service: mariadb |

Zabbix Serverのデータを保存するMariaDBのサービス状態を取得する。

### 4. Itemの設定項目について

今回の監視では、特にKeyの指定が重要となる。

例えば、ApacheのItemで使用した次のKeyを例に説明する。

```text
systemd.unit.info[httpd.service,ActiveState]
```

- `systemd.unit.info`：systemdのサービス情報を取得する。
- `httpd.service`：状態を確認する対象のサービス名。
- `ActiveState`：サービスの稼働状態を取得する項目。

取得値は、通常、稼働中の場合は `active`、停止中の場合は `inactive` となる。

また、Type of informationをTextにすることで、取得した文字列を扱えるようにした。

Update intervalを30秒に設定したため、サービスの状態は30秒間隔で更新される。

### 5. Triggerの追加

Itemで取得したサービス状態を判定し、異常を検知するためにTriggerを追加した。

今回追加したTriggerは、各サービスの最新の取得値が `active` 以外の場合に問題イベントを生成する設定とした。

#### 5.1 共通設定

| 設定項目 | 設定内容 | 説明 |
|---|---|---|
| Name | 各サービス名 is not running | 障害名 |
| Event name | Nameと同じ | イベント表示名 |
| Operational data | 各サービスの状態 | 障害発生時の状態表示 |
| Severity | High | 障害の重要度 |
| OK event generation | Expression | 条件が正常に戻った場合に復旧イベントを生成 |
| PROBLEM event generation mode | Single | 問題イベントを単一で生成 |
| OK event closes | All problems | 正常復帰時に問題を解決する |
| Enabled | 有効 | Triggerを有効化する |

#### 5.2 Triggerの条件式

Apacheの場合は次の式を設定した。

```text
last(/LAMP-Server/systemd.unit.info[httpd.service,ActiveState])<>"active"
```

式の意味は次のとおり。

- `last(...)`：Itemの最新の取得値を参照する。
- `/LAMP-Server/`：監視対象ホストを指定する。
- `systemd.unit.info[...]`：監視対象のサービス状態を取得するItemを指定する。
- `<>`：等しくないことを表す。
- `"active"`：正常な稼働状態を表す。

つまり、Apacheの最新の取得値が `active` 以外の場合に問題と判定する。

他のサービスについても、対象ホスト名とサービス名を変更した同様の条件式を設定した。

#### 5.3 Operational data

Operational dataには、次の形式で設定した。

```text
Apache service state: {ITEM.LASTVALUE1}
```

`{ITEM.LASTVALUE1}` は、対象Itemの最新の取得値を表示するためのマクロである。

これにより、問題イベントの詳細からサービスの状態を確認しやすくする。

#### 5.4 Trigger tags

TriggerにもItemと同様の分類タグを設定した。

| Name | Value |
|---|---|
| component | application |
| service | apache / php-fpm / mysql / nginx / mariadb |

これにより、サービスごとに問題イベントを分類できるようにした。

### 6. 追加したTriggerの確認

Zabbix Web画面から、追加したTriggerが有効になっていることを確認した。

今回追加したTriggerは次の5つである。

| 監視対象ホスト | Trigger名 | Severity |
|---|---|---|
| LAMP-Server | Apache service is not running | High |
| LAMP-Server | PHP-FPM service is not running | High |
| LAMP-Server | MySQL service is not running | High |
| Zabbix server | Nginx service is not running | High |
| Zabbix server | MariaDB service is not running | High |

画面上では、5つのTriggerがEnabledとなり、値がOKであることを確認した。

### 7. Apacheの意図的停止・復旧テスト

追加した監視設定が実際に動作するか確認するため、LAMPサーバー上でApacheを意図的に停止した。

#### 7.1 Apacheの停止

LAMPサーバーで次のコマンドを実行した。

```bash
sudo systemctl stop httpd
```

Apacheを停止することで、Zabbixがサービス停止を検知できるか確認した。

#### 7.2 障害検知の確認

Zabbix Web画面のMonitoringからProblemsを開き、LAMP-ServerにApacheの障害が表示されることを確認した。

表示された障害は次のとおり。

```text
Apache service is not running
```

SeverityはHighとなっており、Apacheの停止が問題イベントとして検出された。

#### 7.3 Apacheの復旧

LAMPサーバーでApacheを再起動した。

```bash
sudo systemctl start httpd
```

#### 7.4 復旧検知の確認

Apacheの再起動後、Zabbixが次のデータ取得を行うまで待機した。

今回のItemは30秒間隔で更新する設定であるため、停止・復旧操作の直後に画面へ反映されるとは限らない。

その後、Problems画面で対象の障害がRESOLVEDとなり、正常状態に戻ったことを確認した。


### 8. 監視設定の結果

今回の作業により、LAMPサーバーとZabbix監視サーバーの主要サービスを個別に監視できるようになった。

追加した監視項目は次の5つである。

- LAMPサーバー：Apache
- LAMPサーバー：PHP-FPM
- LAMPサーバー：MySQL
- Zabbix監視サーバー：Nginx
- Zabbix監視サーバー：MariaDB

また、各サービスに対してTriggerを設定し、Apacheの停止・復旧テストによって、障害イベントの生成と解決を確認した。

今回の作業は、サービスが起動しているかどうかを監視する基本的な設定である。

Webページの応答、PHPの実行、データベースへの接続など、アプリケーション全体が正常に動作しているかを確認する監視については、今後の追加作業とする。

## 学んだこと

- Zabbixでは、Itemによって監視対象の情報を取得し、Triggerによって取得した値を条件式で判定することで、障害を検知できることを学んだ。
- `systemd.unit.info` を使用することで、systemdで管理されているApacheやPHP-FPM、MySQLなどのサービス状態を取得できることを学んだ。
- ItemのKeyにサービス名と取得する情報を指定することで、監視対象のサービスを個別に設定できることを学んだ。
- ItemのUpdate intervalを30秒に設定した場合、30秒ごとに監視データが取得されるため、サービスの停止や復旧が画面に反映されるまでに時間差が発生することを学んだ。
- Triggerの条件式に `last()` を使用することで、Itemの最新の取得値を参照し、サービスが正常状態である `active` 以外になった場合に障害として判定できることを学んだ。
- TriggerのSeverityを設定することで、検知した障害の重要度を分類できることを学んだ。
- Operational dataに `{ITEM.LASTVALUE1}` を指定することで、障害発生時に監視Itemの最新の取得値を表示できることを学んだ。
- ItemとTriggerにタグを設定することで、監視対象のサービスや用途ごとに情報を分類できることを学んだ。
- サービスの状態を監視するだけでは、Webサイトやアプリケーションが正常に動作しているかまでは判断できないため、HTTP応答やデータベース接続など、目的に応じた監視項目を追加する必要があることを学んだ。
- Apacheを意図的に停止することで、Zabbixがサービス停止を検知してProblemイベントを生成し、再起動によって正常状態に戻るとResolvedになることを確認し、障害検知から復旧確認までの基本的な流れを学んだ。

## 今後の課題

今回の作業では、主要サービスの状態監視とApacheの停止・復旧テストまでを実施した。

今後は、次の項目を追加・確認する予定である。

- 実際のディスク構成に合わせたUnsupported Itemの修正
- ファイルシステムの容量・使用率監視の確認
- HTTPによるWebサイトの応答監視
- PHPおよびWordPressの動作確認
- MySQL・MariaDBの接続状態や応答確認
- 障害発生時のメールなどによる通知設定
- 必要に応じたログ監視の追加

これらは次の監視機能拡張作業として実施する。

## 参考資料

1. Zabbix公式資料

   - Zabbix 7.0 Documentation
     https://www.zabbix.com/documentation/7.0/en/manual

   - Zabbix agent
     https://www.zabbix.com/documentation/7.0/en/manual/config/items/itemtypes/zabbix_agent

   - Item
     https://www.zabbix.com/documentation/7.0/en/manual/config/items

   - Trigger
     https://www.zabbix.com/documentation/7.0/en/manual/config/triggers

   - Trigger expression
     https://www.zabbix.com/documentation/7.0/en/manual/config/triggers/expression

   - Problem and recovery events
     https://www.zabbix.com/documentation/7.0/en/manual/config/events

2. systemd関連資料

   - systemd.unit
     https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html

   - systemctl
     https://www.freedesktop.org/software/systemd/man/latest/systemctl.html