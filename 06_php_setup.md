
# 06. PHP Setup

## 目的

PHP 7系をインストールし、Apacheと連携してWebブラウザからPHPを実行できる環境を構築する。

## 作業内容

- 標準リポジトリでPHP 7系が利用できるか確認する
- Remiリポジトリを導入する
- PHP 7.4.33をインストールする
- PHPのバージョンを確認する
- ApacheのMPMをpreforkに変更する
- ApacheにPHPモジュールが読み込まれていることを確認する
- WebブラウザからPHPが実行できることを確認する

## 確認・調査した内容

### 1. PHPのバージョン確認

#### 実行したコマンド

- `sudo dnf info php`

#### 実行結果

- 標準リポジトリで提供されているPHPは8.3.36だった。
- 課題で必要なPHPは7系のため、標準リポジトリではなくサードパーティリポジトリを利用することにした。

### 2. Remiリポジトリの導入

標準リポジトリでPHP 7系を利用できなかったため、Remiリポジトリを利用した。

#### EPELのインストール

実行したコマンド：

- `sudo dnf install epel-release`

実行結果：

- EPELリポジトリをインストールした。

#### CRBの有効化

実行したコマンド：

- `sudo crb enable`

実行結果：

- CRBリポジトリを有効化した。

#### Remiリポジトリのインストール

実行したコマンド：

- `sudo dnf install https://rpms.remirepo.net/enterprise/remi-release-10.rpm`

実行結果：

- Remiリポジトリをインストールした。

### 3. PHP 7.4の有効化

#### 実行したコマンド

- `sudo dnf module list php`
- `sudo dnf module reset php`
- `sudo dnf module enable php:remi-7.4`
- `sudo dnf info php`

#### 実行結果

- 利用可能なPHPのモジュール一覧を確認した。
- RemiのPHP 7.4モジュールが提供されていることを確認した。
- 既存のPHPモジュール設定をリセットした。
- `php:remi-7.4` を有効化した。
- インストール対象のPHPが7.4.33であることを確認した。
- Repositoryは `remi-modular`、Architectureは `aarch64` だった。

### 4. PHPのインストール

#### 実行したコマンド

- `sudo dnf install php php-cli php-fpm`
- `php -v`

#### 実行結果

- PHP本体、CLI、PHP-FPMをインストールした。
- 関連パッケージも含めてインストールが完了した。
- PHP 7.4.33がインストールされていることを確認した。
- Zend Engine v3.4.0、Zend OPcache v7.4.33を確認した。

#### 補足

- PHP 7.4は2022年11月28日にサポートが終了している。
- 今回は課題の指定に合わせてPHP 7.4を使用した。

### 5. ApacheとPHPの連携確認

PHPをインストールした後、ApacheがPHPモジュールを読み込んでいるか確認した。

#### 実行したコマンド

- `sudo httpd -M | grep php`
- `sudo httpd -M`

#### 実行結果

- PHPモジュールがApacheに読み込まれていなかった。
- Apacheでは `mpm_event_module` が有効になっていた。

#### PHP関連パッケージの確認

実行したコマンド：

- `rpm -qa | grep -E '^php|^php-fpm'`

確認結果：

- PHP本体、CLI、PHP-FPMなどのパッケージがインストールされていた。

#### Apache関連ファイルの確認

実行したコマンド：

- `rpm -ql php | grep -E 'libphp|httpd|conf.modules'`

確認できたファイル：

- `/etc/httpd/conf.d/php.conf`
- `/etc/httpd/conf.modules.d/15-php.conf`
- `/usr/lib64/httpd/modules/libphp7.so`

PHPモジュールの設定を確認するため、次のコマンドを実行した。

- `cat /etc/httpd/conf.modules.d/15-php.conf`

確認結果：

- PHPモジュールはprefork MPMが有効な場合に読み込まれる設定になっていた。
- Apacheのevent MPMとPHP側の設定が合っていなかった。

### 6. ApacheのMPM変更

PHP 7.4のApache用モジュールを読み込ませるため、ApacheのMPMをeventからpreforkに変更した。

#### 設定ファイル

- `/etc/httpd/conf.modules.d/00-mpm.conf`

#### バックアップ

- `/etc/httpd/conf.modules.d/00-mpm.conf.bak`

#### 変更前の状態

- prefork：無効
- worker：無効
- event：有効

#### バックアップの作成

実行したコマンド：

- `sudo cp -a /etc/httpd/conf.modules.d/00-mpm.conf /etc/httpd/conf.modules.d/00-mpm.conf.bak`

#### 設定ファイルの編集

実行したコマンド：

- `sudo vi /etc/httpd/conf.modules.d/00-mpm.conf`

変更内容：

- preforkのコメントアウトを解除した。
- eventをコメントアウトした。
- workerは無効のままにした。

変更後の設定：

```apache
LoadModule mpm_prefork_module modules/mod_mpm_prefork.so
#LoadModule mpm_worker_module modules/mod_mpm_worker.so
#LoadModule mpm_event_module modules/mod_mpm_event.so
```

Apacheでは複数のMPMを同時に読み込めないため、preforkだけを有効にした。

#### preforkモジュールの確認

実行したコマンド：

- `ls -l /usr/lib64/httpd/modules/mod_mpm_prefork.so`

実行結果：

- preforkモジュールのファイルが存在することを確認した。

#### Apacheの構文チェック

実行したコマンド：

- `sudo httpd -t`

実行結果：

- `Syntax OK` を確認した。

#### Apacheの再起動

実行したコマンド：

- `sudo systemctl restart httpd`
- `sudo systemctl status httpd`

実行結果：

- Apacheを再起動した。
- `active (running)` で稼働していることを確認した。

#### PHPモジュールの読み込み確認

実行したコマンド：

- `sudo httpd -M`

確認結果：

- `mpm_prefork_module (shared)` が読み込まれていることを確認した。
- `php7_module (shared)` が読み込まれていることを確認した。

### 7. WebブラウザからのPHP動作確認

Apache経由でPHPが実行できるか確認するため、2つ目のVirtualHostにテストファイルを作成した。

#### 作成したファイル

- `/var/www/yuto2/php-test.php`

#### 実行したコマンド

- `sudo vi /var/www/yuto2/php-test.php`

#### PHPファイルの内容

```php
<?php echo "PHP Version: " . PHP_VERSION; ?>
```

#### 確認したURL

- `http://yuto2-hbtask.local/php-test.php`

#### 確認結果

- Safariで `PHP Version: 7.4.33` と表示された。
- Apache経由でPHPコードが実行できることを確認した。

#### テストファイルの削除

実行したコマンド：

- `sudo rm /var/www/yuto2/php-test.php`
- `ls /var/www/yuto2/`

実行結果：

- PHPのテストファイルを削除した。
- テストファイルが残っていないことを確認した。



## 学んだこと

- PHPはサーバー側で実行されるプログラミング言語で、Webページに動的な内容を表示するために使用されることを学んだ。
- PHPにはCLIがあり、ターミナルから実行する方法と、Apache経由でWebブラウザから実行する方法があることを学んだ。
- PHPをインストールしただけではApacheから実行できるとは限らず、Apache側でPHPを処理するための設定が必要になることを学んだ。
- ApacheにはMPMという処理方式があり、今回使用したPHP 7.4のApache用モジュールではpreforkが必要だったため、Apacheの設定を変更して連携させた。
- 標準リポジトリで必要なバージョンが提供されていない場合、Remiなどの外部リポジトリを利用してインストールできることを学んだ。


## 参考資料

### 1. Remi公式資料

- Remi Repository
  https://rpms.remirepo.net/

### 2. Apache公式資料

- Apache HTTP Server 2.4 - Multi-Processing Modules（MPM）
  https://httpd.apache.org/docs/2.4/en/mpm.html

- Apache HTTP Server 2.4 - MPM prefork
  https://httpd.apache.org/docs/2.4/mod/prefork.html

### 3. PHP公式資料

- PHP Manual - PHP-FPM
  https://www.php.net/manual/ja/install.fpm.php
