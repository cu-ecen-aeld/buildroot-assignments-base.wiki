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
* Select wireless tools package under the Networking section of Target Packages.
* Change the network structure in the wpa_supplicant.conf file with corresponding BSSID, passsword and passkey management employed. 

3. After setting up the necessary packages and the files in the rootfs_external overlay directory,execute the make command in the buildroot directory. 

4. Burn the sdcard.img file to the raspberry pi. 

5. Upon boot verify your connectivity by running the ifconfig command and ping command. 

6. Congrats your Raspberry Pi is connected to a WiFi Network! 

modify the wpa_supplicant.conf depending on your Wifi Network as below
------------------------------------------------------------------
|                                                                |
|  network = {                                                   |
|              ssid="YouR WiFi Network Name"                     |
|              #psk="PASSWORD"                                   |
|              key_mgmt=NONE                                     |
|                                                                |
|             }                                                  |
|                                                                |
|                                                                |
|                                                                |
|                                                                |
------------------------------------------------------------------