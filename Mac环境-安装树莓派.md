
1.官网下载镜像:
   https://www.raspberrypi.org/downloads/raspbian/
   可选择1:2019-07-10-raspbian-buster-lite.zip 可下载种子（2019-07-10-raspbian-buster-lite.zip.torrent）加速下载
        2:2019-07-10-raspbian-buster.zip  同理
2.启动台->打开 启动应用 "SD Card Formatter"

3.启动台->打开 启动应用 "BalenaEtcher" 选择 2019-07-10-raspbian-buster-lite.zip 完成烧写

4.配置wifi
   在boot目录创建wpa_supplicant.conf (/boot/wpa_supplicant.conf),内容如下
   
     country=CN
     ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
     update_config=1

     network={
       ssid="xiaofen_home"
       psk="wjl19840305"
       key_mgmt=WPA-PSK
       priority=5
     }
    network={
       ssid="Guest"
       psk="shunwang8899"
       key_mgmt=WPA-PSK
       priority=1
    }

5.开启ssh登陆
   创建文件 /boot/ssh（空文件）启动ssh

6.VPN(蒲公英可选）
    1.  6.1 开机启动并，登陆树莓派 ssh pi@ip  密码:raspberry (默认)
1.      6.2 下载蒲公英客户端:wget  https://pgy.oray.com/download/dl?id=58 
1.      6.3  重命名 mv dl\?id\=58 PgyVPN mv PgyVPN  PgyVPN-1.0.0-arm.deb
1.      6.4. 安装 sudo dpkg -i PgyVPN-1.0.0-arm.deb
1.      6.5  启动蒲公英sudo pgyvpn 输入用户名xxxx 密码 xxxx 


7. 修改分区
    *    7.1 sudo nano /etc/dphys-swapfile 
*             添加 CONF_SWAPSIZE=1024
*        7.2 sudo /etc/init.d/dphys-swapfile stop
*        7.3 sudo /etc/init.d/dphys-swapfile start

8.安装python3 环境
      sudo apt install python3-dev python3-pip 
9.pip3 升级
      pip3 install --upgrade pip