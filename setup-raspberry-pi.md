# setup

https://qiita.com/hishi/items/8bdfd9d72fa8fe2e7573 を見ながら。

## 書き込み

* https://etcher.io/ をダウンロード
* https://www.raspberrypi.org/downloads/raspbian/ raspbian liteをダウンロード
* Etcherを起動してダウンロードしたイメージをSDに書き込み
* 完了したらSDを一度取り外して、再度接続
* `boot` という名前のDiskが見えるので、Consoleからssh有効化のためのファイル作成

  ```sh
  touch /Volumes/boot/ssh
  ```
* USB経由のネットワーク接続を有効化

  ```sh
  vi /Volumes/boot/cmdline.txt
  
  dwc_otg.lpm_enable=0 console=serial0,115200 console=tty1 root=PARTUUID=4d3ee428-02 rootfstype=ext4 elevator=deadline fsck.repair=yes rootwait modules-load=dwc2,g_ether quiet init=/usr/lib/raspi-config/init_resize.sh
  # modules-load=dwc2,g_ether を追加
  ```

  ```sh
  echo "dtoverlay=dwc2" >> /Volumes/boot/config.txt
  ```

## 起動

* 内側のUSBでmacと接続。しばらくするとssh接続出来るようになる。

  ```sh
  ssh pi@raspberrypi.local
  # password: raspberry
  ```
* パスワード変更

  ```sh
  passwd
  ```

## Wifi 設定

* SSIDのパスワード設定

  ```sh
  vi wifi-{ap-name}.txt
  sudo sh -c 'wpa_passphrase {ap-name} < wifi-{ap-name}.txt >> /etc/wpa_supplicant/wpa_supplicant.conf'
  sudo wpa_cli -i wlan0 reconfigure
  ```
* 接続確認

  ```sh
  ifconfig wlan0
  # ip確認出来る
  iwgetid wlan0
  # AP名確認出来る
  ```

* Wifi経由でssh繋がるか確認のため、いったん電源切って、外側のUSBに繋いで起動

  ```sh
  ssh pi@raspberrypi.local
  ifconfig
  # usb0 が繋がっていないことを確認
  ```
## 乱数生成器を使う

* `/dev/hwrng` があればHW乱数生成器がある。これを `dev/random` などで使えるようにする。

  ```sh
  sudo apt-get install rng-tools
  ```

## Node.jsのインストール
https://qiita.com/pochy9n/items/870c9cfd72343d5ec41e このへんを参考に。

* arch確認

  ```sh
  uname -a
  # Linux raspberrypi 4.14.50+ #1122 Tue Jun 19 12:21:21 BST 2018 armv6l GNU/Linux
  ```
  * `armv6l` だった

* https://nodejs.org/ja/download/ からarchにあったイメージをダウンロード

  ```sh
  wget https://nodejs.org/dist/v8.11.3/node-v8.11.3-linux-armv6l.tar.xz
  ```
* 展開して配置

  ```sh
  cd /usr/local
  sudo xzcat ~/node-v8.11.3-linux-armv6l.tar.xz | sudo tar xvf -
  sudo ln -s node-v8.11.3-linux-armv6l nodejs
  ```

  ```sh
  vi ~/.profile

  if [ -d "/usr/local/nodejs/bin" ] ; then
    PATH="/usr/local/nodejs/bin:$PATH"
  fi
  ```

  ```sh
  . ~/.profile
  ```

  ```sh
  node -v
  # v8.11.3
  ```

## SPIの有効化ほか

* `raspi-config` で以下を設定する
  * SPIを有効化
  * UARTからのshellを無効化して、プログラムからアクセス有効化
  * boot時のnetwork待ちを無効化

### SPIを有効化

* `5 Interfacing Options` -> `P4 SPI` -> `<Yes>`
* 再起動後、 `/dev/spi*` があることを確認
  ```sh
  ls /dev/spi*
  ```

### UART

* `5 Interfacing Options` -> `P6 Serial` -> `Login Sehll <No>` -> `Serial Port Hardware Enabled <Yes>`

### 起動時network待ちを無効化

* `3 Boot Options` -> `B2 Wait wor network at boot` -> `<No>`

## Git のインストール

* 実行するコードをgithubから直接clone出来るようにする。
* gitのインストール

  ```sh
  sudo apt-get --no-install-recommends install git
  ```

* github アクセス用のCredential作成

  ```sh
  ssh-keygen -t rsa -b 4096
  ```

* github に出来上がった鍵を登録
  * `~/.ssh/id_rsa.pub` の 中身を https://github.com/settings/keys に追加する



# Image Backup

イメージバックアップをしておく。

* device名の確認

  ```sh
  #RasPiのSDを刺す前に確認
  df -h
  
  #RasPiのSDを刺してもう一度確認
  df -h
  Filesystem                                                   Size   Used  Avail Capacity    iused               ifree 
  %iused  Mounted on
  (中略)
  /dev/disk2s1                                                 43Mi   22Mi   21Mi    51%          0                   0  100%   /Volumes/boot
  ```

  * RasPiは `/dev/disk2` らしいことが分かる。

* イメージの保存

  ```sh
  diskutil umountDisk /dev/disk2
  sudo dd if=/dev/rdisk2 of=raspi-img.dmg bs=4m
  ```

 