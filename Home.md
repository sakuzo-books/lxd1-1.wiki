# 概要

このWikiは『これは使える！LXDコンテナで作るLinux学習環境 ―環境構築編―』のサポートページです。

# 履歴
2021/12/28 KDPより初版出版

# 正誤情報

* P14 : 4.仮想マシンのネットワーク設定を変更します。
  * 誤
  ```
  ＜設定変更前>
  root@ubuntu:~#
  root@ubuntu:~# vi 00-installer-config.yaml
  network:
    ethernets:
  ```
  
  * 正
  ```
  ＜設定変更前>
  root@ubuntu:~#
  root@ubuntu:~# vi /etc/netplan/00-installer-config.yaml
  network:
    ethernets:
  ```

* P15 : 4.仮想マシンのネットワーク設定を変更します。
  * 誤
  ```
  ＜設定変更後＞
  root@ubuntu:~#
  root@ubuntu:~# vi 00-installer-config.yaml
  network:
    ethernets:
  ```
  
  * 正
  ```
  ＜設定変更後＞
  root@ubuntu:~#
  root@ubuntu:~# vi /etc/netplan/00-installer-config.yaml
  network:
    ethernets:
  ```