
# 0５. Apache Setup

## 目的

Apache HTTP Serverをインストールし、Webページを表示できる環境を構築する。

## 作業内容

- Apache 2.4系をインストールする
- Apacheを自動起動するように設定する
- TCP 80番ポートをFirewallで許可する
- Webブラウザからアクセスできることを確認する
- VirtualHostを設定する
- 2つのホスト名で異なるWebページを表示できることを確認する

## 確認・調査した内容

### 1. Apacheのインストール

#### 実行したコマンド

- `sudo dnf info httpd`
- `sudo dnf install httpd`

#### 実行結果

- インストール前にパッケージ情報を確認。
- Apache HTTP Server 2.4.63をインストールした。
- インストールは正常に完了した。

### 2. Firewallの設定

#### 変更内容

- HTTP通信で使用するTCP 80番ポートを許可した。
- 設定を永続化し、Firewallに反映した。

#### 実行したコマンド

- `sudo firewall-cmd --permanent --add-port=80/tcp`
- `sudo firewall-cmd --reload`

#### 実行結果

- TCP 80番ポートが許可されていることを確認した。

### 3. Apacheの起動・自動起動設定

#### 実行したコマンド

- `sudo systemctl enable --now httpd`

#### 実行結果

- Apacheの自動起動を有効化した。
- Apacheを起動した。
- サービスが `active (running)` で稼働していることを確認した。

### 4. Webブラウザでの動作確認

#### 確認内容

- MacのSafariからAlmaLinuxのIPアドレスにアクセスした。

#### アクセス先

- `http://192.168.64.3/`

#### 確認結果

- AlmaLinuxのWeb Server Test Pageが表示された。
- ApacheがHTTPリクエストに正常に応答することを確認した。

### 5. VirtualHostの設定

#### 変更内容

- Apacheの設定ファイルに2つのVirtualHostを追加した。
- それぞれ異なるDocumentRootを指定した。
- ホスト名ごとにアクセスログとエラーログを分けて設定した。

#### 設定ファイル

- `/etc/httpd/conf/httpd.conf`

#### バックアップ

- `/etc/httpd/conf/httpd.conf.bak`

#### VirtualHostの設定内容

**1つ目**

- ServerName：`yuto-hbtask.local`
- DocumentRoot：`/var/www/yuto/`
- Access Log：`/var/log/httpd/yuto_access.log`
- Error Log：`/var/log/httpd/yuto_error.log`

**2つ目**

- ServerName：`yuto2-hbtask.local`
- DocumentRoot：`/var/www/yuto2/`
- Access Log：`/var/log/httpd/yuto2_access.log`
- Error Log：`/var/log/httpd/yuto2_error.log`

#### Webページの作成

- `/var/www/yuto/index.html`
- `/var/www/yuto2/index.html`

それぞれ異なるタイトルとメッセージを設定した。

#### 実行したコマンド

- `sudo cp -a /etc/httpd/conf/httpd.conf /etc/httpd/conf/httpd.conf.bak`
- `sudo mkdir -p /var/www/yuto`
- `sudo mkdir -p /var/www/yuto2`
- `sudo vi /var/www/yuto/index.html`
- `sudo vi /var/www/yuto2/index.html`
- `sudo vi /etc/httpd/conf/httpd.conf`
- `sudo httpd -t`
- `sudo httpd -S`
- `sudo systemctl restart httpd`
- `sudo systemctl status httpd`

#### 実行結果

- `httpd -t` で `Syntax OK` を確認した。
- `httpd -S` で2つのVirtualHostが認識されていることを確認した。
- Apacheを再起動し、設定を反映した。
- Apacheが `active (running)` で稼働していることを確認した。

### 6. Mac側hostsファイルの設定

#### 変更内容

- MacのhostsファイルにLinuxサーバーのIPアドレスと2つのホスト名を登録した。

#### 設定ファイル

- `/etc/hosts`

#### 追加した設定

`192.168.64.3 yuto-hbtask.local yuto2-hbtask.local`

#### 確認内容

- `ping` コマンドでホスト名からIPアドレスを解決できることを確認した。
- Macから各ホスト名にアクセスできることを確認した。

### 7. VirtualHostの動作確認

#### 確認したURL

- `http://yuto-hbtask.local`
- `http://yuto2-hbtask.local`

#### 確認結果

- `yuto-hbtask.local` では「Welcome to Yuto Web Site!」が表示された。
- `yuto2-hbtask.local` では「Welcome to Yuto2 Web Site!」が表示された。
- 2つのホスト名で異なるWebページが表示されることを確認した。
- Linux側からの `curl` による確認でも、2つ目のVirtualHostから正しいHTMLが返されることを確認した。
- Mac側からの `curl -v` によるHTTP接続でも、HTTP 200 OKと正しいHTMLが返されることを確認した。



## 学んだこと

- ApacheはWebサーバーとして、ブラウザからのHTTPリクエストを受け取り、Webページを返す役割があることを学んだ。
- VirtualHostを使うことで、1つのApacheサーバーで複数のWebサイトを管理できることを学んだ。
- DocumentRootでWebサイトのファイルを配置するディレクトリを指定できることを学んだ。
- hostsファイルにIPアドレスとホスト名を登録することで、ローカル環境でもホスト名を使ってWebサイトにアクセスできることを学んだ。


## 参考資料

### 1. Red Hat公式資料

- Red Hat Enterprise Linux 10 - Apache HTTP Webサーバーの設定
  https://docs.redhat.com/ja/documentation/red_hat_enterprise_linux/10/html/deploying_web_servers_and_reverse_proxies/setting-up-the-apache-http-web-server

### 2. Apache公式資料

- Apache HTTP Server 2.4 - httpdコマンドのマニュアル
  https://httpd.apache.org/docs/2.4/programs/httpd.html

### 3. curl公式資料

- curl - コマンドラインオプションのマニュアル
  https://curl.se/docs/manpage.html

### 4. Linux公式マニュアル

- Linux man-pages - pingコマンドのマニュアル
  https://man7.org/linux/man-pages/man8/ping.8.html
