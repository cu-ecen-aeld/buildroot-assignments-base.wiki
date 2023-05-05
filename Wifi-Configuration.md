# Overview 

This page describes how to setup Wifi on Buildroot.  A working example for Raspberry Pi can be found [HERE](https://github.com/cu-ecen-aeld/final-project-akshithaluguri22/tree/38c40bdd80d2c051e11bd4c4c6c3b97de463cd8e)

# Introduction 
Wi-Fi is most preferred wireless form of communication for mobile devices with an Wi-Fi chip embedded into it. Many a time we require to connect to the internet in order to download packages and transmit messages implementing lightweight protocol such as MQTT.
This page helps to install the necessary firmware and packages which are necessary for connecting to a wireless network. 

### Steps to setup Wi-Fi on Buildroot:

1. Build a default configuration of Build root for raspberry pi (3/4) with glibc toolchain.
``` 
-> make menuconfig(inside buildroot) > toolchain > C library > glibc 
```
Note: If you already Built the image with c library configuration(uClibc-ng) you should first clean the build and then build it again after changing. Clean build is specified [HERE](https://github.com/akshithaluguri22/final-project-AkshithAluguri-Appcode/wiki/Configurations#clean-build).

2. Change the /dev management to Dynamic using devtmpfs + mdev
```
-> System Configuration > /dev management > Dynamic using devtmpfs + mdev
```

3. Set the path to rootfs_overlay in System configuration and create a folder in base external
```
-> System Configuration > Root filesystem overlay directories > ../base_external/rootfs_overlay 
```

4. Select the Wi-Fi firmware to include it in Build root. in older versions of buildroot this package is in firmware, but in newer versions its under firmware > brcmfmac-sdio-firmware-rpi.
```
-> Target packages > hardware handling > Firmware > rpi-wifi-firmware or brcmfmac-sdio-firmware-rpi-wifi(under brcmfmac-sdio-firmware-rpi) 
```

5. Select the wpa_supplicant and others under it.
```
-> Target packages -> Networking applications -> wpa_supplicant 
and select nl80211 support, autoscan, wpa_passphrase binary.
```

6. Add dhcpcd package
```
-> Target packages -> Networking applications -> dhcpcd 
```

7. For SSH support add dropbear package
```
-> Target packages -> Networking applications -> dropbear 
```

8. Make sure ifupdown scripts is selected in Networking applications.

9. Set up the necessary files in rootfs_overlay directory as below to setup the wlan0 interface on raspberry pi. It has interfaces file to setup the wlan0 interface while S40network connects to the configured WiFi network through wpa_supplicant.conf file.
![image](https://user-images.githubusercontent.com/51955220/234746084-66a91099-a92b-4eba-b3c9-b2babbae3c64.png)

-> Check this for [reference](https://github.com/cu-ecen-aeld/final-project-akshithaluguri22/commit/38c40bdd80d2c051e11bd4c4c6c3b97de463cd8e#diff-997cdeaf71e7cdb9ccb1068eda56c366fb8eb11f2ebdd609740fd284e0795e9d) 

-> Change the Wifi details in the wpa_supplicant.conf file with corresponding SSID, passsword and passkey management. 

-> You can modify the wpa_supplicant.conf depending on your Wifi Network as below:
  
  network={
    ssid="YouR WiFi Network Name"
    psk="PASSWORD"
    proto=RSN
    key_mgmt=WPA-PSK
    pairwise=CCMP
    auth_alg=OPEN
  }

10. Build the Image using the make or ./build.sh

11. Burn the sdcard.img to the raspberry pi. 

12. Once the raspberry pi boots up, WiFi is connected automatically. You can check if the Wi-Fi is connected using "ifconfig" or "ping" commands.

13. Congrats your Raspberry Pi is connected to a WiFi Network! 

### OUTPUT

The final ifconfig and iwconfig results should be as below and you should be able to ping www.google.com as below : 

![ifconfig](https://github.com/cu-ecen-5013/buildroot-assignments-base/blob/d2f99490983320d1300ec6cea1ac0d5c6aa39d80/Images/20200423_001710.jpg)

![ping](https://github.com/cu-ecen-5013/buildroot-assignments-base/blob/d2f99490983320d1300ec6cea1ac0d5c6aa39d80/Images/20200423_001910.jpg)

### Common Issues and debug steps:

1. After startup see if the brcmfmac package is loaded. by using command: lsmod

2. if brcmfmac is not laoded you can load it by modprobe brcmfmac. and then do command: [PATH TO S40network] restart (exmaple: /etc/bin/S40network restart) to restart your network.

3. ifup wlan0 and ifdown wlan0 can be used to turn on WiFi on or off.

4. To connect to SSH from Laptop you can use: <RPi_username>@<IP_ADDRESS>

5. If the Raspberry pi connects to Wifi IP_Address can be found by command : ifconfig by using a display.

6. Without display You can use an [Advanced IP address Scanner](https://www.advanced-ip-scanner.com/) to check the IP address of the devices that are connected to your WiFi. Then connect through SSH.

7. After completing above setup, you might have some trouble logging into target(pi) via SSH.
You may be asked to provide password during ssh as shown below:

![image](https://user-images.githubusercontent.com/89766346/161404249-ae22d56a-05b6-44f1-90a9-dee639ca6b6f.png)

To resolve above issue, we must edit /etc/ssh/sshd_config as follows:
1. uncomment and change PermitRootLogin parameter to yes
2. uncomment and change PermitEmptyPasswords to yes

Now, execute "passwd" command in raspberry Pi and enter password as "root" and retype password again as "root".

Now, try logging into target (pi) via SSH as **root**, enter password also as **root**. You will successfully access the target.

### Clean Build:

1. Create a file "clean.sh" with 
```
#!/bin/bash
make -C ./buildroot distclean
```
in your root directory, and run it. 

2. If a perfectly clean build is needed with new configuration. Delete the configuration files, so that it can create new configuration file. These are at /base_external/configs (ex: aesd_rpi_defconfig) and /buildroot/.config.

# REFERENCE LINKS

Please refer to the below mentioned links as referenced while building this page :

[https://blog.crysys.hu](https://blog.crysys.hu/2018/06/enabling-wifi-and-converting-the-raspberry-pi-into-a-wifi-ap/)

[https://www.raspberrypi.org](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md)

