# 01. Linux Distribution Selection

## 目的

LAMP環境構築に使用するLinux OSを選定する。

## 作業内容

- Macの環境情報を確認する
- Linuxの候補を調べる
- 各OSの特徴や対応状況を比較する
- 使用するOSを決定する

## 調査・確認した内容

### 1. Macの環境

Linuxを動作させるホスト環境として、以下のMacBookを使用する。

| 項目 | 環境 |
|---|---|
| 機種 | MacBook Air |
| チップ | Apple M4 |
| CPU | 10コア |
| メモリ | 16 GB |
| OS | macOS Sequoia 15.2 |
| アーキテクチャ | arm64 |
| ストレージ空き容量 | 171 GiB |

確認コマンド：

- `sw_vers`：macOSのバージョン確認
- `system_profiler SPHardwareDataType`：ハードウェア情報の確認
- `uname -m`：CPUアーキテクチャの確認
- `df -h /`：ストレージ容量の確認

### 2. 候補OSの特徴

#### AlmaLinux

- RHEL系のLinuxディストリビューション
- RHELとの互換性を重視している
- 無料で利用できる
- 長期的なサポートを提供している
- SELinuxやfirewalldなど、企業向けサーバーで利用される管理機能を扱える
- 企業向けシステムや長期運用するサーバーに適している

#### Ubuntu Server

- Debian系のLinuxディストリビューション
- Canonical社が提供しているサーバー向けOS
- 利用者や学習情報が多く、初心者でも学習しやすい
- Web開発やクラウド環境でも広く利用されている
- LTS（長期サポート）版が提供されている
- 基本OSは無料で利用できる

#### Debian

- Debian系のLinuxディストリビューション
- コミュニティ主導で開発されている
- 安定性を重視したリリース方針
- APTによるパッケージ管理を採用している
- Webサーバーやデータベースサーバーなど、幅広い用途に利用できる

### 3. 選定理由

今回の課題では、Firewallの起動・有効化やSELinuxの無効化など、Linuxサーバーの基本的な管理設定が求められている。

AlmaLinuxはRHELとの互換性を重視したディストリビューションであり、SELinuxやfirewalldなどのサーバー管理機能を学習する環境として適していると考えた。

また、MacBook M4で利用可能なARM64（aarch64）版が提供されていることも選定理由の一つである。

以上の理由から、今回のLAMP環境構築にはAlmaLinuxを採用する。

## 参考資料

### Linuxの選定・特徴

- Red Hat：https://www.redhat.com/ja/topics/linux/whats-the-best-linux-distro-for-you
- Linux Server Distributions：https://www.stephane-robert.info/en/docs/linux/fundamentals/discover-linux/server-distributions/


## 学んだこと

- LinuxにはRHEL系やDebian系などの系統があり、OSによってパッケージ管理方法やセキュリティ管理機能が異なる。
- RHEL系ではDNF、Debian系ではAPTを使用してソフトウェアを管理する。
- AlmaLinuxはRHELとの互換性を重視しており、企業向けサーバーの管理技術を学ぶのに適している。
- Ubuntu Serverは情報量が多く、Web開発やクラウド環境など幅広い用途で利用されている。
- Debianは安定性を重視したLinuxディストリビューションである。
- 今回の課題ではSELinuxやfirewalldの設定が求められているため、これらを標準的に扱うAlmaLinuxを選定した。