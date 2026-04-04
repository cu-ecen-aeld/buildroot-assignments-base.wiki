# AESD Beaglebone Black Buildroot Instructions

This page includes notes about setting up Beaglebone Black hardware using AESD buildroot assignments.
## Buildroot Configuration

Follow the instructions in [Setting up Buildroot for Hardware Builds](Setting-up-Buildroot-for-Hardware-Builds) using the instructions below for step 2.

2. Make the changes to support Beaglebone Black as shown in [this merge request](https://github.com/cu-ecen-5013/buildroot-assignments-base/pull/1).  If you are in sync with the master branch you can use
```
git fetch buildroot-base
git merge buildroot-base/hw-beaglebone-black
```
to merge in the changes.  If not in sync, you can copy the changes in manually based on referencing the merge request.

You can also build based on the completed buildroot implementation branch at [this link](https://github.com/cu-ecen-5013/buildroot-assignments-base/tree/hw-beaglebone-black-br-2019.05)

## Test Image
To test your hardware, you can use the known working image at [this link](https://o365coloradoedu-my.sharepoint.com/:u:/g/personal/anfe4291_colorado_edu/IQDc77cPqDGDS57Hka-DPNgiASBbY-eisxMGf9s9e5IEG24?e=MQegfR).  This should work with the instructions below.

# Hardware Overview
See the [System Reference Manual](https://github.com/beagleboard/beaglebone-black/wiki/System-Reference-Manual) for a detailed overview of the hardware platform.
![beaglebone_black_overview](https://github.com/beagleboard/beaglebone-black/wiki/media/image29.jpg)
See [this section](https://github.com/beagleboard/beaglebone-black/wiki/System-Reference-Manual#432-key-components) for a hardware overview of key components

# Flashing to external SDCard
The BeagleBone Black supports booting from either an internal eMMC or an external sdcard.  We are going to start by using the external SDCard to boot and run the buildroot OS.  

See instructions in [Flashing Images to SD Card](Flashing-Images-to-SDCard) for details.

# Applying Power
Most of the lab hardware kits don't include a power supply, so you should use a mini USB cable for power.

# Booting from SDcard
1. Insert the programmed sdcard into the card reader on the BeagleBone Black.
2. Ensure the BeagleBone Black is powered off (reset is not enough)
3. Follow the instructions in [this link](https://github.com/beagleboard/beaglebone-black/wiki/System-Reference-Manual#67_Boot_Configuration) to select MMC0 (microSD) boot by holding down the "Boot Switch" as shown in the hardware diagram at [this link](https://github.com/beagleboard/beaglebone-black/wiki/System-Reference-Manual#431-connectors-leds-and-switches) while applying power.  Note that you need to apply power at this step, reset is not enough to force boot from sdcard.  You need to do this each time you apply power.

# Connecting to the device

You have several options to connect to the terminal on the device.  Many will use SSH server, such as the dropbear installation we used in previous assignments, to interact with hardware.

## Connecting through Keyboard/Monitor
I expect the mini HDMI connection should work with a monitor and USB keyboard but have not yet verified this myself.  Please let me know if you are able to confirm this.

## Connecting through Ethernet
If you boot with the Ethernet port connected to a router, the device should obtain an address via DHCP. However, it might not be obvious which address is asigned until you can login via some other means.  If you are connected to a local router you can use the router status page to find the device labeled "beaglebone" and the corresponding IP address.  You can also use a network scanning application like [Angry IP](https://angryip.org/download/#windows) to list the IP addresses on your current network.  You can look for an IP address which responds to ping when connected, then drops off when you unplug the network cable the device.

## Connecting through USB gadget Ethernet Driver
The BeagleBone Black supports a USB "gadget" ethernet driver, which allows you to create a network connection via the USB Client port using a Mini-USB cable.  The [default configuration file](https://github.com/cu-ecen-5013/buildroot-assignments-base/blob/hw-beaglebone-black/base_external/rootfs_overlay_beaglebone/etc/network/interfaces) uses `192.168.0.2` for this address.  To connect from your Linux host system or virtual machine, you should configure the gadget interface for an IP address on this network, for instance `192.168.0.1`

When the system boots up you should see a "manufacturer ECM Gadget" listed in your VirtualBox USB passthrough options located at the bottom right of your VirtualBox VM window
![image](https://user-images.githubusercontent.com/227565/67645067-19c7b700-f8ec-11e9-802b-09bbc1c42d27.png)
![image](https://user-images.githubusercontent.com/227565/67645055-04eb2380-f8ec-11e9-82ec-0fdba28eff4a.png)

Click this to pass through to the virtual machine.
Then go to the network settings page inside your UbuntuVM.  You should see a USB Ethernet Option which you can turn on
![image](https://user-images.githubusercontent.com/227565/67645094-45e33800-f8ec-11e9-90cb-bf1ef78489fa.png)

Click settings and go to the IPv4 section.  Click "Manual" IPv4 method and set address and netmask to 192.168.0.1 and 255.255.255.0 respectively

![image](https://user-images.githubusercontent.com/227565/67645117-63180680-f8ec-11e9-9472-1d2f95b99eab.png)

Click apply

You should now be able to ping your hardware at 192.168.0.2.  If not, try disconnecting and reconnecting the USB device from the virtual machine and retry.

Once you are able to ping successfully, you can use ssh to login to the system, by adding and configuring the dropbear SSH server as done with previous assignments.

If there is a significant delay in getting the SSH login running, please refer to the section “Customize the Linux kernel configuration” section on pg. 14 of [this](https://bootlin.com/doc/training/buildroot/buildroot-labs.pdf) document. This delay could be because of the lack of a hardware number generator. 

## Connecting through serial terminal
If you aren't able to connect through network successfully, you can also connect through the TTL serial port (FTDI) connection.  This requires a TTL to serial converter like [this one](https://www.sparkfun.com/products/12977) which can be connected to the serial debug header as shown in [this section of the reference manual](https://github.com/beagleboard/beaglebone-black/wiki/System-Reference-Manual#figure-54-serial-debug-header).  Use a terminal emulation program like [Tera Term](https://ttssh2.osdn.jp/index.html.en) on Windows or minicom on Linux to connect with 115200 8,n,1 connection parameters.
