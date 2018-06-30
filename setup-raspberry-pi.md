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
