# Overview 

This page describes how to setup Wifi on Buildroot.  A working example for Raspberry Pi can be found at [this pull request](https://github.com/cu-ecen-5013/buildroot-assignments-base/pull/14)

# Introduction 
Wi-Fi is most preferred wireless form of communication for mobile devices with an Wi-Fi chip embedded into it. Many a time we require to connect to the internet in order to download packages and transmit messages implementing lightweight protocol such as MQTT.
This branch installs the necessary firmware and packages which are necessary for connecting to a wireless network. 

# Implementation Steps

1. Make the default configuration for raspberry pi 3.

2. Then make menuconfig the default configuration in order to implement the below changes: 

* Change the toolchain to glibc.
* Set the /dev management to Dynamic using  devtmfps + mdev in System Configuration.
* Set the rootfs_ovelay option to base_external in System Configuration 
* Select rpi-wifi-firmware in the below navigation path : Target packages -> Hardware handling -> Firmware -> rpi-wifi-firmware
*  Select the wpa_supplicant package under below path as follows : Target packages -> Networking applications -> wpa_supplicant.
* Select the nl80211 support and  Install wpa_passphrase binary in the wpa_supplicant menu as above. 
* The rootfs overlay has interfaces file to setup the wlan0 interface while S40network connects to the configured WiFi network through wpa_supplicant.conf file.
* Select wireless tools and iw package under the Networking section of Target Packages.
* Change the network structure in the wpa_supplicant.conf file with corresponding BSSID, passsword and passkey management employed. 

3. After setting up the necessary packages and the files in the rootfs_external overlay directory,execute the make command in the buildroot directory. 

4. Burn the sdcard.img file to the raspberry pi. 

5. Upon boot verify your connectivity by running the ifconfig command and ping command. 

6. Congrats your Raspberry Pi is connected to a WiFi Network! 

7. modify the wpa_supplicant.conf depending on your Wifi Network as below:
  
  network={
    ssid="YouR WiFi Network Name"
    psk="PASSWORD"
    proto=RSN
    key_mgmt=WPA-PSK
    pairwise=CCMP
    auth_alg=OPEN
  }

8. You can use ifup wlan0 or ifdown wlan0 to turn on wifi on or off. However It is turned up on startup by default. 

# OUTPUT

The final ifconfig and iwconfig results should be as below and you should be able to ping www.google.com as below : 

![ifconfig](https://github.com/cu-ecen-5013/buildroot-assignments-base/blob/d2f99490983320d1300ec6cea1ac0d5c6aa39d80/Images/20200423_001710.jpg)

![iwconfig](https://github.com/cu-ecen-5013/buildroot-assignments-base/blob/d2f99490983320d1300ec6cea1ac0d5c6aa39d80/Images/20200423_002316.jpg)

![ping](https://github.com/cu-ecen-5013/buildroot-assignments-base/blob/d2f99490983320d1300ec6cea1ac0d5c6aa39d80/Images/20200423_001910.jpg)

# NOTE:
  After completing above setup, you might have some trouble logging into target(pi) via SSH.
You may be asked to provide password during ssh as shown below:

![image](https://user-images.githubusercontent.com/89766346/161404249-ae22d56a-05b6-44f1-90a9-dee639ca6b6f.png)

To resolve above issue, we must edit /etc/ssh/sshd_config as follows:
1. uncomment and change PermitRootLogin parameter to yes
2. uncomment and change PermitEmptyPasswords to yes

Now, execute "passwd" command in raspberry Pi and enter password as "root" and retype password again as "root".

Now, try logging into target (pi) via SSH as **root**, enter password also as **root**. You will successfully access the target.

# REFERENCE LINKS

Please refer to the below mentioned links as referenced while building this page :

[https://blog.crysys.hu](https://blog.crysys.hu/2018/06/enabling-wifi-and-converting-the-raspberry-pi-into-a-wifi-ap/)

[https://www.raspberrypi.org](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md)

