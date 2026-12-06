# 10b. Monitoring Network and IP Management

## 目的

ZabbixによるLAMP環境の監視では、監視サーバーと監視対象サーバーのIPアドレスを使用して通信を行う。

しかし、今回の仮想環境では共有ネットワークを使用しており、サーバーの起動やネットワーク環境の変化によってIPアドレスが変更されることがあった。

IPアドレスが変更されると、Zabbix Webに登録した接続先IPアドレスと実際のIPアドレスが一致しなくなり、監視サーバーからLAMPサーバーへ接続できなくなる問題が発生する。

当初はネットワーク構成を変更してIPアドレスを安定させる方法を検討し、ブリッジ接続の利用を試みた。しかし、今回の仮想化環境では設定方法の確認や構成変更に時間と技術的な負担がかかることが分かった。

そこで、ネットワーク構成そのものを変更するのではなく、IPアドレスが変更された場合に必要な設定を自動更新するシェルスクリプトを作成する方針に変更した。

本作業では、監視サーバーのIPアドレスを実行時に引数として渡し、そのIPアドレスを使用してLAMPサーバー側のZabbix Agent 2設定ファイルとFirewallの許可設定を更新する仕組みを構築する。

## 作業内容

- 共有ネットワーク環境におけるIPアドレス変動の確認
- IPアドレスを安定させるためのネットワーク構成の検討
- ブリッジ接続への変更の検討
- シェルスクリプトによる自動化方針の決定
- 実行時の引数による監視サーバーIPの取得
- IPアドレスの妥当性確認処理の作成
- Zabbix Agent 2設定ファイルのバックアップ
- Zabbix Agent 2設定ファイルの書き換え
- Firewallの既存許可ルールの削除と新しい許可ルールの追加
- 前回使用した監視サーバーIPの記録
- Zabbix Agent 2の再起動処理の追加
- スクリプトの構文確認と実行
- Zabbix Webでの監視状態の確認

## 確認・調査した内容

### 1. 共有ネットワーク環境における問題

ZabbixでLAMPサーバーを監視するためには、監視サーバーからLAMPサーバーのZabbix Agent 2へ接続できる必要がある。

そのため、Zabbix Webに登録するLAMPサーバーのIPアドレスと、実際にLAMPサーバーへ割り当てられているIPアドレスが一致している必要がある。

しかし、今回の環境では共有ネットワークを使用していたため、仮想マシンの起動などによってIPアドレスが変わることがあった。

当初は監視サーバーのIPアドレスを固定して運用する方針だったが、ネットワーク側のIPアドレスが変動すると、設定済みの接続先と実際のIPアドレスが一致しなくなる問題が発生した。

この問題を解決するため、ネットワーク構成そのものを見直すことにした。

### 2. ブリッジ接続への変更検討

共有ネットワーク環境でIPアドレスを安定させる方法として、ブリッジ接続への変更を検討した。

ブリッジ接続を利用すれば、仮想マシンをホスト側のネットワークに直接接続する構成に変更できるため、IPアドレスの管理方法を見直せると考えた。

今回の環境では、監視サーバーとLAMPサーバーで異なる仮想化方式を使用していた。

- 監視サーバー：QEMU
- LAMPサーバー：Apple Virtualization

LAMPサーバーの `hostnamectl` では、仮想化方式が `apple` と表示されていた。

この環境でブリッジ接続を実現するためには、仮想化ソフトウェア側のネットワーク設定についても調査する必要があった。

また、ホスト側のネットワーク設定を利用してIPアドレスを追加し、そのIPアドレスを使用して通信する方法も検討したが、想定した構成では利用できなかった。

さらに、LAMPサーバーをQEMUへ移行する方法も検討した。

しかし、仮想化方式を変更してもIPアドレスを安定させられる保証はなく、構成変更に必要な作業量や残りの作業期間を考えると、負担が大きいと判断した。

### 3. シェルスクリプトによる自動化方針

ネットワーク構成の変更を続けるよりも、IPアドレスが変更された場合に必要な設定を自動更新する方が、短期間で実現できると考えた。

そこで、LAMPサーバー内にシェルスクリプトを作成し、実行時に監視サーバーのIPアドレスを指定する方式を採用した。

今回の仕組みでは、監視サーバー側で現在のIPアドレスを手動で確認し、その値をLAMPサーバー上のスクリプトに渡す。

実行例：

```bash
./zabbix-ip-update.sh 192.168.71.2
```

スクリプト内では、受け取ったIPアドレスを変数に格納し、その変数を使用して以下の処理を行う。

1. IPアドレスの妥当性確認
2. Agent設定ファイルのバックアップ
3. Agent設定ファイルの書き換え
4. Firewallの古い許可ルールの削除
5. Firewallへの新しい許可ルールの追加
6. 前回のIPアドレスの記録更新
7. Agent 2の再起動
8. 実行結果の確認

これにより、IPアドレスが変更されるたびに設定ファイルを手作業で編集する必要をなくす。

### 4. 作業時のネットワーク情報

今回の作業で確認したIPアドレスは以下のとおり。

| 項目 | IPアドレス |
|---|---|
| 監視サーバー | 192.168.71.2 |
| LAMPサーバー | 192.168.70.3 |
| Agent 2の待受ポート | TCP 10050 |
| Zabbix Serverのポート | TCP 10051 |

Agent 2の設定ファイルは以下の場所にある。

```text
/etc/zabbix/zabbix_agent2.conf
```

作業開始時に確認した設定は以下のとおり。

```text
Server=192.168.70.2
ServerActive=192.168.70.2
Hostname=LAMP-Server
```

また、Firewallには以前の監視サーバーIPである `192.168.65.2` を接続元とする10050番ポートの許可ルールが登録されていた。

## 実施内容

### 1. LAMPサーバーの状態確認

まず、LAMPサーバーにSSH接続し、Zabbix Agent 2が正常にインストールされ、稼働していることを確認した。

#### インストール済みパッケージの確認

```bash
rpm -q zabbix-agent2
```

実行結果：

```text
zabbix-agent2-7.0.32-release2.el10.aarch64
```

#### サービスの稼働状態確認

```bash
systemctl is-active zabbix-agent2
```

実行結果：

```text
active
```

#### 自動起動設定の確認

```bash
systemctl is-enabled zabbix-agent2
```

実行結果：

```text
enabled
```

#### Agent設定の確認

```bash
sudo grep -E '^(Server|ServerActive|Hostname|ListenPort)=' /etc/zabbix/zabbix_agent2.conf
```

実行結果：

```text
Server=192.168.70.2
ServerActive=192.168.70.2
Hostname=LAMP-Server
```

#### 10050番ポートの待受確認

```bash
sudo ss -lntp | grep 10050
```

実行結果では、Zabbix Agent 2がTCP 10050番ポートで待ち受けていることを確認した。

### 2. Firewallの現在の設定確認

現在有効なゾーンを確認した。

```bash
sudo firewall-cmd --get-active-zones
```

実行結果：

```text
public (default)
  interfaces: enp0s1
```

現在のFirewall設定を確認した。

```bash
sudo firewall-cmd --list-all
```

さらに、Rich Ruleを確認した。

```bash
sudo firewall-cmd --list-rich-rules
```

```bash
sudo firewall-cmd --permanent --list-rich-rules
```

実行結果では、以下の許可ルールが確認できた。

```text
rule family="ipv4" source address="192.168.65.2/32" port port="10050" protocol="tcp" accept
```

runtimeとpermanentの両方に古い許可ルールが登録されていた。

### 3. シェルスクリプトの作成

LAMPサーバーのホームディレクトリにスクリプトファイルを作成した。

```bash
vi zabbix-ip-update.sh
```

最初は、実行時に指定したIPアドレスを受け取って表示するだけの処理を作成した。

```bash
#!/bin/bash

MONITOR_IP="$1"

if [ -z "$MONITOR_IP" ]; then
    echo "ERROR: Monitor server IP is required."
    echo "Usage: ./zabbix-ip-update.sh <monitor_ip>"
    exit 1
fi

echo "Monitor server IP: $MONITOR_IP"
echo "IP address received successfully."
```

実行権限を付与した。

```bash
chmod +x zabbix-ip-update.sh
```

実行した。

```bash
./zabbix-ip-update.sh 192.168.71.2
```

実行結果：

```text
Monitor server IP: 192.168.71.2
IP address received successfully.
```

引数で渡したIPアドレスを変数 `MONITOR_IP` に格納できることを確認した。

### 4. IPアドレスの妥当性確認処理

誤ったIPアドレスが設定ファイルに反映されないよう、IPv4形式と各オクテットの範囲を確認する処理を追加した。

```bash
if [[ ! "$MONITOR_IP" =~ ^[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+$ ]]; then
    echo "ERROR: Invalid IPv4 address format."
    exit 1
fi

IFS='.' read -r A B C D <<< "$MONITOR_IP"

for OCTET in "$A" "$B" "$C" "$D"; do
    if [[ ! "$OCTET" =~ ^[0-9]{1,3}$ ]] ||
       (( 10#$OCTET > 255 )); then
        echo "ERROR: Invalid IPv4 address."
        exit 1
    fi
done

echo "IP address validation: SUCCESS"
```

IPアドレスが指定されていない場合や、IPv4として不正な値が指定された場合はエラー終了するようにした。

### 5. Agent設定ファイルのバックアップ

変更対象の設定ファイルとバックアップ先を変数で指定した。

```bash
CONFIG_FILE="/etc/zabbix/zabbix_agent2.conf"
BACKUP_DIR="/etc/zabbix/backup"
BACKUP_FILE="$BACKUP_DIR/zabbix_agent2.conf.bak"
```

バックアップ保存先を作成した。

```bash
sudo mkdir -p "$BACKUP_DIR"
```

設定ファイルをバックアップした。

```bash
sudo cp -a "$CONFIG_FILE" "$BACKUP_FILE"
```

バックアップファイルは毎回同じファイル名を使用し、実行前の設定で上書きする方式とした。

これにより、バックアップファイルが実行のたびに増加することを防いだ。

バックアップファイルの保存先：

```text
/etc/zabbix/backup/zabbix_agent2.conf.bak
```

### 6. Agent設定ファイルの書き換え

設定ファイルの `Server` と `ServerActive` を、実行時に指定したIPアドレスへ置換する処理を追加した。

```bash
sudo sed -i \
    -e "s|^Server=.*|Server=$MONITOR_IP|" \
    -e "s|^ServerActive=.*|ServerActive=$MONITOR_IP|" \
    "$CONFIG_FILE"
```

`Server` はPassive Checkで接続を許可する監視サーバーを指定する。

`ServerActive` はActive Checkで接続する監視サーバーを指定する。

`Hostname=LAMP-Server` はZabbix Web側のホスト名と一致させる必要があるため、変更しないことにした。

書き換え後、設定内容を確認する処理も追加した。

```bash
SERVER_RESULT=$(sudo grep '^Server=' "$CONFIG_FILE")
ACTIVE_RESULT=$(sudo grep '^ServerActive=' "$CONFIG_FILE")

if [ "$SERVER_RESULT" != "Server=$MONITOR_IP" ] ||
   [ "$ACTIVE_RESULT" != "ServerActive=$MONITOR_IP" ]; then
    echo "ERROR: Configuration verification failed."
    exit 1
fi
```

### 7. Firewallの許可ルール更新処理

LAMPサーバーでは、監視サーバーからAgent 2へ接続するため、TCP 10050番ポートの許可ルールを更新する必要がある。

古い監視サーバーIPと新しい監視サーバーIPを変数で管理するようにした。

初回実行時は、以前のFirewall設定で確認したIPアドレス `192.168.65.2` を初期値として使用する。

```bash
INITIAL_OLD_IP="192.168.65.2"
```

前回使用したIPアドレスを記録するファイルを指定した。

```bash
IP_STATE_FILE="$BACKUP_DIR/monitor-ip.txt"
```

記録ファイルが存在する場合はその内容を取得し、存在しない場合や内容が空の場合は初期値を使用する。

```bash
if [ -f "$IP_STATE_FILE" ]; then
    OLD_MONITOR_IP=$(sudo cat "$IP_STATE_FILE")
else
    OLD_MONITOR_IP=""
fi

if [ -z "$OLD_MONITOR_IP" ]; then
    OLD_MONITOR_IP="$INITIAL_OLD_IP"
fi
```

次に、古いルールと新しいルールを変数として作成した。

```bash
OLD_RULE="rule family=\"ipv4\" source address=\"$OLD_MONITOR_IP/32\" port port=\"10050\" protocol=\"tcp\" accept"

NEW_RULE="rule family=\"ipv4\" source address=\"$MONITOR_IP/32\" port port=\"10050\" protocol=\"tcp\" accept"
```

古い許可ルールが存在する場合に削除する処理を追加した。

runtime設定：

```bash
sudo firewall-cmd --remove-rich-rule="$OLD_RULE"
```

permanent設定：

```bash
sudo firewall-cmd --permanent --remove-rich-rule="$OLD_RULE"
```

続いて、新しい許可ルールを追加した。

runtime設定：

```bash
sudo firewall-cmd --add-rich-rule="$NEW_RULE"
```

permanent設定：

```bash
sudo firewall-cmd --permanent --add-rich-rule="$NEW_RULE"
```

既に同じルールが登録されている場合は追加をスキップするようにし、重複登録を防ぐ処理も組み込んだ。

### 8. 前回のIPアドレスを記録

Firewall更新後、次回実行時に古いIPアドレスを判別できるよう、新しい監視サーバーIPを記録する処理を追加した。

```bash
echo "$MONITOR_IP" | sudo tee "$IP_STATE_FILE" >/dev/null
```

これにより、次回の実行では前回のIPアドレスを取得して、古いFirewallルールの削除に利用できる。

記録ファイル：

```text
/etc/zabbix/backup/monitor-ip.txt
```

### 9. Firewall更新結果の確認

runtimeとpermanentの両方の設定を確認する処理を追加した。

```bash
sudo firewall-cmd --list-rich-rules
```

```bash
sudo firewall-cmd --permanent --list-rich-rules
```

実行後の結果：

```text
rule family="ipv4" source address="192.168.71.2/32" port port="10050" protocol="tcp" accept
```

runtimeとpermanentの両方で、古い `192.168.65.2/32` の許可ルールが削除され、新しい `192.168.71.2/32` の許可ルールが登録されたことを確認した。

### 10. Zabbix Agent 2の再起動処理

設定ファイルを書き換えただけでは、稼働中のAgent 2に変更内容が反映されない。

そのため、スクリプトの最後にAgent 2を再起動する処理を追加した。

```bash
sudo systemctl restart zabbix-agent2
```

再起動に成功したかを確認するため、以下の処理を追加した。

```bash
if sudo systemctl is-active --quiet zabbix-agent2; then
    echo "Zabbix Agent 2: ACTIVE"
else
    echo "ERROR: Zabbix Agent 2 is not active."
    sudo systemctl status zabbix-agent2 --no-pager
    exit 1
fi
```

これにより、再起動後のサービス状態を確認してから完了メッセージを表示するようにした。

### 11. スクリプトの構文確認と実行

スクリプトの構文を確認した。

```bash
bash -n zabbix-ip-update.sh
```

何も表示されなかったため、構文チェックは成功した。

実行権限を付与した。

```bash
chmod +x zabbix-ip-update.sh
```

今回の監視サーバーIPを引数として指定し、スクリプトを実行した。

```bash
./zabbix-ip-update.sh 192.168.71.2
```

実行結果では、以下の内容を確認できた。

- IPアドレスの妥当性確認：成功
- Agent設定ファイルのバックアップ：成功
- `Server` の更新：成功
- `ServerActive` の更新：成功
- 古いFirewallルールの削除：成功
- 新しいFirewallルールの追加：成功
- runtime設定の更新：成功
- permanent設定の更新：成功
- 前回IPアドレスの記録更新：成功
- Zabbix Agent 2の再起動：成功
- Agent 2の稼働状態：ACTIVE

最終的に以下のメッセージが表示された。

```text
All configuration updates completed.
Zabbix Agent 2 restarted successfully.
```

### 12. Zabbix Webでの監視状態確認

スクリプトによる設定変更後、Zabbix WebでLAMPサーバーの監視状態を確認した。

最初の設定変更時は、Agent 2の再起動処理がスクリプトに含まれていなかったため、設定ファイルの変更後もAgentが古い設定で稼働していた。

その結果、Zabbix WebではLAMPサーバーのAgentが利用できない状態となり、接続エラーが表示された。

#### 発生したエラー

```text
Get value from agent failed:
cannot read response:
cannot read from socket:
[104] Connection reset by peer
```

原因を確認したところ、Agent設定ファイルを書き換えた後にサービスを再起動していなかったことが分かった。

そこで、手動で以下のコマンドを実行した。

```bash
sudo systemctl restart zabbix-agent2
```

再起動後、監視通信が復旧することを確認した。

この結果を踏まえ、スクリプトの最後にAgent 2の再起動処理を追加した。

最終版のスクリプトでは、設定更新後にAgent 2が自動的に再起動され、サービスがACTIVEになることを確認した。

## 学んだこと

- 共有ネットワーク環境では、仮想マシンの起動やネットワーク環境の変化によってIPアドレスが変更される場合があることを学んだ。
- ブリッジ接続を利用することでネットワーク構成を変更できるが、仮想化環境によって設定方法や利用条件が異なることを理解した。
- ネットワーク構成そのものを変更する方法だけでなく、IPアドレスの変化に合わせて設定を更新する方法も有効であることを学んだ。
- シェルスクリプトでは、実行時に引数を渡すことで、同じ処理を異なるIPアドレスに対して利用できる。
- `$1` は実行時に渡された最初の引数を表し、変数に代入することで後続の処理に利用できる。
- `if` による条件分岐や `for` による繰り返し処理を組み合わせることで、エラー確認や設定変更を自動化できる。
- `grep` は設定内容の検索や確認、`sed` は設定ファイルの文字列置換に利用できる。
- 設定ファイルを変更する前にバックアップを作成することで、問題が発生した際に元の設定へ戻せる。
- Firewallにはruntimeとpermanentの2種類の設定があり、両方を更新する必要がある。
- Zabbix Agent 2の `Server` はPassive Checkで接続を許可する監視サーバーを指定し、`ServerActive` はActive Checkで接続する監視サーバーを指定する。
- Agentの設定ファイルを変更した後は、サービスを再起動して変更内容を反映させる必要がある。
- 自動化では、処理を実行するだけでなく、実行結果やサービスの状態を確認することも重要である。

## 今後の運用方針

今回の環境では、ネットワーク構成の変更によってIPアドレスを完全に固定する方法ではなく、変更されたIPアドレスに合わせて設定を更新する方法を採用した。

今後は以下の手順で運用する。

1. 監視サーバーの現在のIPアドレスを確認する。
2. LAMPサーバーで `zabbix-ip-update.sh` を実行する。
3. 実行時に監視サーバーのIPアドレスを引数として指定する。
4. Agent設定とFirewall設定が更新されることを確認する。
5. Agent 2が正常に再起動したことを確認する。
6. Zabbix Web側では、LAMPサーバーの接続先IPアドレスを手動で変更する。

名前解決による接続方式も検討したが、今回は採用せず、Zabbix Web側で接続先IPアドレスを直接管理する方針とした。

また、バックアップファイルは1つに統一し、実行前の設定で上書きする方式とした。

## 参考資料

### 1. Zabbix公式資料

- Zabbix 7.0 Documentation  
  https://www.zabbix.com/documentation/7.0/

- Zabbix Agent 2  
  https://www.zabbix.com/documentation/7.0/en/manual/concepts/agent2

### 2. AlmaLinux・firewalld関連資料

- AlmaLinux公式サイト  
  https://almalinux.org/

- firewalld公式ドキュメント  
  https://firewalld.org/documentation/

### 3. GNU Bash・Linuxコマンド関連資料

- GNU Bash Reference Manual  
  https://www.gnu.org/software/bash/manual/

- GNU sed  
  https://www.gnu.org/software/sed/manual/
