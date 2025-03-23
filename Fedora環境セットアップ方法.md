# chromebookでのインストールUSBの作成
* chromebookにLinuxOSのISOイメージをダウンロードしておく
* ChromeBookにUSBを挿しておく
* Chromeの`Chromebook Recovery Utility`拡張機能を追加する
* リカバリーユーティリティを起動し、歯車マークをクリック
* ローカルイメージを使用を選択
* USBメモリを選択し、作成

# surface-linuxのインストール
* `sudo dnf config-manager addrepo --from-repofile=https://pkg.surfacelinux.com/fedora/linux-surface.repo`
* `sudo dnf install --allowerasing kernel-surface iptsd libwacom-surace`
* `sudo dnf install kernel-surface-devel`
* `sudo dnf install surface-secureboot`
* `sudo systemctl enable --now linux-surface-default-watchdog.path`
* `sudo linux-surface-default-watchdog.py`

# 日本語入力有効化
* `sudo dnf install ibus ibus-mozc`
* `ibus-daemon -drx`

# NerdFontのインストール
* `https://www.nerdfonts.com/font-downloads`にアクセスし、`JetBraionsMono Nerd Font`をダウンロード
* `unzip`コマンドで解凍後、`mkdir ~/.local/share/fonts && mv * ~/.local/share/fonts`

# バッテリ設定
## tlp
* `sudo dnf install tlp tlp-rdw`
* `sudo systemctl enable --now tlp`
* `sudo vi /etc/tlp.conf`で下記の内容を記述
```
RUNTIME_PM_ON_BAT=auto
RUNTIME_PM_ON_AC=auto
```