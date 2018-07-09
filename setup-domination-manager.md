# domination-managerのセットアップ

## clone

* git cloneする

  ```sh
   git@github.com:soranchu/domination-manager.git
  ```

## device tree overlay

https://github.com/fivdi/onoff/wiki/Enabling-Pullup-and-Pulldown-Resistors-on-The-Raspberry-Pi

* GPIOをPullupするため、 `dts` から `dtb` を生成

  ```sh
  cd domination-manager
  dtc -@ -I dts -O dtb -o my-gpio.dtb my-gpio.dts
  sudo cp my-gpio.dtb /boot/overlays
  ```

* config.txt に追加する

  ```sh
  sudo vi /boot/config.txt
  ```
  
  ```sh
  # 最後に追加
  # add gpio pullup setting
  device_tree_overlay=overlays/my-gpio.dtb
  ```

## 自動起動

* systemd に登録して、自動起動するようにする

  ```sh
  sudo cp systemd/domination-manager.service /etc/systemd/system/
  sudo systemctl enable domination-manager
  ```

* 起動することの確認

  ```sh
  sudo systemctl start domination-manager
  sudo systemctl stop domination-manager
  sudo systemctl restart domination-manager
  ```
