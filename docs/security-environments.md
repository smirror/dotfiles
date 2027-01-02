# 必要時に使うセキュリティツール環境

対象は、Kali LinuxやParrot OSに含まれるツールです。現在は利用頻度が低いため、ホストのグローバル環境には入れず、確認済みの隔離環境を必要時に使えるようにします。ホストのapt、Brew、npm、pipで一式を導入しません。

| 必要な用途 | 環境の候補 | 準備するもの |
| --- | --- | --- |
| CLIツール一式をすぐ使う | 公式 `parrotsec/security` イメージ | 収録ツール、アーキテクチャ、最終イメージのdigestを確認する |
| KaliのCLIツールを選んで使う | 公式 `kalilinux/kali-rolling` を基にしたイメージ | 別の検証用PCで選んだツールを一度ビルドし、完成したイメージのdigestとパッケージ一覧を記録する |
| デスクトップツール、ハードウェア接続、コンテナで提供できないネットワーク機能を使う | 専用のKali・Parrot VM | 対応する配布イメージ・バージョンを選んで検証し、ホストとの連携範囲を明示する |

Kaliの標準Dockerベースには、既定のツールをまとめたメタパッケージが含まれていません。ParrotのsecurityイメージにはCLIツールのメタパッケージが含まれますが、デスクトップアプリは意図的に除外されています。[Kaliの公式Dockerガイド](https://www.kali.org/docs/containers/using-kali-docker-images/)と[Parrotの公式イメージ一覧](https://parrotsec.org/docs/containers/parrot-on-docker/)を参照してください。

将来すぐに使えるよう、準備・固定済みのイメージを起動する運用を目指します。毎回の起動時にaptの更新・インストールをすると、その時点のリポジトリに結果が依存するため行いません。ベースイメージのdigestだけでは、ビルド時に後から取得したパッケージまでは固定できません。完成したツールイメージのdigestとパッケージのバージョンを記録します。同じ内容を再ビルドするには、適切なパッケージリポジトリのスナップショットも必要です。ローリング配布では、実在しない恒久的な安定版番号ではなく、確認した日付付きイメージを固定します。

初回のイメージ取得には時間がかかります。別PCで事前にキャッシュするかは任意です。この定義は、現在のPCでのイメージ取得・ビルド・起動・先行取得やVM導入を許可するものではありません。具体的なdigestの登録・検証はまだ行っておらず、そのまま実行できる起動コマンドもありません。次に実装する場合は、既定の環境を一つ選び、最終イメージを固定して、検証用PCで小さな明示的な起動スクリプトを用意します。

ホームディレクトリ全体やDockerソケットはマウントしません。最初はマウントなしとし、必要な対象・出力先・ネットワークだけを明示的に追加します。汎用的な回避策としてホストネットワーク、特権モード、デバイスアクセスを有効にせず、必要なら適切なVMを選びます。ツール環境の起動と、特定の対象へのネットワーク検査の許可は別です。この計画では既存のホストアプリを削除しません。

## 参考記録：Parrot OSのデュアルブートとセキュアブート

現在は使っていません。Parrot OSをPCへ直接導入していた2021〜2022年の手順を、情報として残したものです。現在の版では動作を確認していません。上記の方針は変わらず、通常はコンテナかVMを使います。

### GRUBと時刻

- `/etc/default/grub` を編集し、`sudo update-grub` で反映します。
- Windowsと時刻がずれる場合は、`timedatectl set-local-rtc true` でハードウェア時計を現地時刻として扱います。

### 自分の鍵による署名

shimを最初に起動し、自分の鍵（MOK）で署名したGRUBとカーネルを読み込ませる構成です。起動用ファイルを置き換えるため、誤ると起動できなくなります。実行前にEFIシステムパーティションをバックアップし、復旧用の起動メディアを用意してください。

```sh
sudo apt install shim-signed sbsigntool efitools

# 既存のブートローダーをshimから呼び出される名前に変え、shimを配置する。
sudo mv /boot/efi/EFI/Parrot/bootx64.efi /boot/efi/EFI/Parrot/grubx64.efi
sudo cp /usr/lib/shim/shimx64.efi /boot/efi/EFI/Parrot/bootx64.efi
sudo cp /usr/lib/shim/mmx64.efi /boot/efi/EFI/Parrot/

# 鍵と証明書を作り、証明書をMokManagerから登録できる場所に置く。
openssl req -newkey rsa:2048 -nodes -keyout MOK.key -new -x509 -sha256 -days 3650 -subj "/CN=my Machine Owner Key/" -out MOK.crt
openssl x509 -outform DER -in MOK.crt -out MOK.cer
sudo cp MOK.cer /boot/efi/

# カーネルを更新するたびに署名し直す。
sudo sbsign --key MOK.key --cert MOK.crt --output /boot/vmlinuz-linux /boot/vmlinuz-linux
sudo sbsign --key MOK.key --cert MOK.crt --output /boot/efi/EFI/Parrot/grubx64.efi /boot/efi/EFI/Parrot/grubx64.efi
```

- `/boot/vmlinuz-linux` は当時の記録のままです。実際のカーネルのファイル名を `ls /boot/vmlinuz-*` で確認して置き換えます。
- `MOK.key` は秘密鍵です。リポジトリに保存しません。
