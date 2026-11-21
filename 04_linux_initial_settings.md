
# 04. Linux Initial Settings

## 目的

AlmaLinuxの初期設定を行い、課題で指定されたサーバー環境を構築する。

## 作業内容

- タイムゾーンをJSTに設定する
- NTPサーバーを設定し、時刻同期を行う
- Firewallを起動・有効化する
- SELinuxを無効化する

## 確認・調査した内容

### 1. タイムゾーンをJSTに設定する

#### 確認した内容
- 変更前からタイムゾーンは `Asia/Tokyo` だった。
- システム時刻の同期状態は `yes` だった。

#### 実行したコマンド・結果
- `timedatectl` でタイムゾーンと時刻同期状態を確認。
- 既にJSTに設定されていたため、変更は不要だった。

### 2. NTPサーバーを設定し、時刻同期を行う

#### 確認した内容
- `chronyd` は起動済みで、自動起動も有効だった。
- 変更前はAlmaLinuxのNTPプールが設定されていた。
- 課題で指定されたNTPサーバーに変更することにした。

#### 変更内容
- `/etc/chrony.conf` のNTPサーバー設定を変更。
- 変更前：`pool 2.almalinux.pool.ntp.org iburst`
- 変更後：
  - `server ntp1.jst.mfeed.ad.jp iburst`
  - `server ntp2.jst.mfeed.ad.jp iburst`
  - `server ntp3.jst.mfeed.ad.jp iburst`
- DHCPから取得するNTPサーバー設定を無効化するため、`sourcedir /run/chrony-dhcp` をコメントアウトした。

#### 実行したコマンド
- `sudo cp -a /etc/chrony.conf /etc/chrony.conf.bak`
- `sudo vi /etc/chrony.conf`
- `sudo systemctl restart chronyd`

#### 実行結果
- 設定ファイルのバックアップを作成。
- 指定された3台のNTPサーバーを設定し、保存した。
- `chronyc sources -v` で3台のサーバーが認識されていることを確認。
- ntp1が同期先として選択され、3台とも通信できていることを確認した。
- `chronyc tracking` で時刻同期状態が正常であることを確認した。

### 3. Firewallを起動・有効化する

#### 確認した内容
- firewalldは既に起動しており、自動起動も有効だった。
- 課題の要件を満たしていたため、追加の設定変更は行わなかった。

#### 実行したコマンド・結果
- `systemctl status firewalld --no-pager` で稼働状態を確認。
- `active (running)` と `enabled` であることを確認した。

### 4. SELinuxを無効化する

#### 確認した内容
- 変更前のSELinuxは `Enforcing` だった。
- `grubby` パッケージがインストール済みであることを確認した。
- Red Hat公式資料を参考に、カーネルコマンドラインに `selinux=0` を追加する方法で無効化することにした。

#### 変更内容
- `grubby` を使用して、カーネル起動パラメーターに `selinux=0` を追加した。
- 設定を反映するため、システムを再起動した。

#### 実行したコマンド

```bash
sudo grubby --update-kernel ALL --args selinux=0
sudo reboot
```

#### 実行結果
- 設定コマンドを実行し、再起動した。
- 再起動後、SSHで再接続した。
- `getenforce` の結果が `Disabled` になっていることを確認した。
- SELinuxの無効化が完了した。

## 補助作業・環境調整（課題範囲外）

### 目的
UTMのコンソールは文字が小さく、カーソル操作やコピー・貼り付けが難しかったため、MacのターミナルからAlmaLinuxを操作できる環境を整える。

### 実施内容
- OpenSSH Serverのインストール状態を確認
- SSHサービスの稼働状態と自動起動設定を確認
- AlmaLinuxのIPアドレスを確認
- MacのターミナルからSSH接続

### 確認結果
- OpenSSH Serverはインストール済み
- SSHサービスは `active (running)` で稼働中
- 自動起動は `enabled`
- AlmaLinuxのIPアドレス：`192.168.64.3`
- MacのターミナルからSSH接続に成功

### SSH接続コマンド

```bash
ssh linuxuser@192.168.64.3
```

### 補足
SSH接続により、MacのターミナルからAlmaLinuxを操作できるようになった。コマンドのコピー・貼り付けが容易になり、作業記録の効率化につながった。

## 詰まったところ・対応

- 初回に作成した仮想マシンで起動時のエラーが発生したため、仮想マシンを再作成し、AlmaLinuxを再インストールした。
- エラーの詳細は保存できておらず、原因は特定できていない。仮想マシンの停止方法が影響した可能性もあるが、断定はできない。
- SELinux無効化後の再起動時、`reboot` のみでは権限エラーになった。`sudo reboot` を実行することで正常に再起動できた。

## 学んだこと

- タイムゾーンは時刻の表示地域を設定するもので、NTPはシステム時刻を正確に保つための仕組みである。
- chronyでは、設定ファイルにNTPサーバーを指定し、`chronyd` で時刻同期を行う。
- `chronyc sources -v` で同期先や通信状態を確認でき、`chronyc tracking` で時刻同期の状態を確認できる。
- Linuxでは、一般ユーザーに許可されていないシステム操作を行う際に `sudo` が必要になる。
- SELinuxはLinuxのアクセス制御を強化するセキュリティ機能であり、無効化するとその保護機能が失われる。

## 参考資料

### Red Hat公式資料

- Red Hat Enterprise Linux 10 - Configuring time synchronization:
  https://docs.redhat.com/ja/documentation/red_hat_enterprise_linux/10/html-single/configuring_time_synchronization/index

- Red Hat Enterprise Linux 10 - Managing system services with systemctl:
  https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/using_systemd_unit_files_to_customize_and_optimize_your_system/managing-system-services-with-systemctl

- Red Hat Enterprise Linux 8 - SELinux の無効化:
  https://docs.redhat.com/ja/documentation/red_hat_enterprise_linux/8/html/using_selinux/enabling_and_disabling_selinux-disabling_selinux_changing-selinux-states-and-modes

### systemd公式資料

- timedatectl Manual:
  https://www.freedesktop.org/software/systemd/man/latest/timedatectl.html
