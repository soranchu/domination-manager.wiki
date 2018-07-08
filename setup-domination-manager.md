# domination-managerのセットアップ

## clone

* git cloneする

  ```sh
   git@github.com:soranchu/domination-manager.git
  ```


## device tree overlay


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

