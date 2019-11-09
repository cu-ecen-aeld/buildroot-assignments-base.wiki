# AESD Beaglebone Black Buildroot Instructions

This page includes notes about setting up Beaglebone Black hardware using AESD buildroot assignments.
## Buildroot Configuration
1. Ensure your build scripts `build.sh`, `save_config.sh` and `shared.sh` are up to date with the versions in the [master branch](https://github.com/cu-ecen-5013/buildroot-assignments-base/tree/master).  If you are in sync with the master branch you can use:
```
git remote add buildroot-base https://github.com/cu-ecen-5013/buildroot-assignments-base.git
git fetch buildroot-base
git merge buildroot-base/master
```
to merge in the changes.  If not, you can copy the content of your scripts manually.

2. Make the changes to support Beaglebone Black as shown in [this merge request](https://github.com/cu-ecen-5013/buildroot-assignments-base/pull/1).  If you are in sync with the master branch you can use
```
git fetch buildroot-base
git merge buildroot-base/hw-beaglebone-black
```
to merge in the changes.  If not in sync, you can copy the changes in manually based on referencing the merge request.

3. Run `clean.sh` and then `build.sh` to remove your buildroot/.config file and generate a new one based on the beaglebone black configuration file.

4. Make any changes to the buildroot configuration necessary using `make menuconfig` in the buildroot directory to pull in your base external packages, enable dropbear and any other necessary packages, and change the root password.

5. Save configuration using `save_config.sh`

6. Run `build.sh` to build the project.  When build completes you should see a `buildroot/output/images/sdcard.img` file generated.  This is an image you can write to an sdcard below.

# Hardware Overview
See the [System Reference Manual](https://github.com/beagleboard/beaglebone-black/wiki/System-Reference-Manual) for a detailed overview of the hardware platform.
![beaglebone_black_overview](https://github.com/beagleboard/beaglebone-black/wiki/media/image29.jpg)
See [this section](https://github.com/beagleboard/beaglebone-black/wiki/System-Reference-Manual#432-key-components) for a hardware overview of key components

# Flashing to external SDCard
The BeagleBone Black supports booting from either an internal eMMC or an external sdcard.  We are going to start by using the external SDCard to boot and run the buildroot OS.  

See instructions in [Flashing Images to SD Card](Flashing-Images-to-SDCard) for details.

# Booting from SDcard
1. Insert the programmed sdcard into the card reader on the BeagleBone Black.
2. Ensure the BeagleBone Black is powered off (reset is not enough)
3. Follow the instructions in [this link](https://github.com/beagleboard/beaglebone-black/wiki/System-Reference-Manual#67_Boot_Configuration) to select MMC0 (microSD) boot by holding down the "Boot Switch" as shown in the hardware diagram at [this link](https://github.com/beagleboard/beaglebone-black/wiki/System-Reference-Manual#431-connectors-leds-and-switches) while applying power.  Note that you should apply power at this step, reset is not enough to force boot from sdcard.

# Connecting through USB gadget Ethernet Driver
The BeagleBone Black supports a USB "gadget" ethernet driver, which allows you to create a network connection via the USB Client port using a Mini-USB cable.  The [default configuration file](https://github.com/cu-ecen-5013/buildroot-assignments-base/blob/hw-beaglebone-black/base_external/rootfs_overlay_beaglebone/etc/network/interfaces) uses `192.168.0.2` for this address.  To connect from your Linux host system or virtual machine, you should configure the gadget interface for an IP address on this network, for instance `192.168.0.1`

When the system boots up you should see a "manufacturer ECM Gadget" listed in your VirtualBox USB passthrough options located at the bottom right of your VirtualBox VM window
![image](https://user-images.githubusercontent.com/227565/67645067-19c7b700-f8ec-11e9-802b-09bbc1c42d27.png)
![image](https://user-images.githubusercontent.com/227565/67645055-04eb2380-f8ec-11e9-82ec-0fdba28eff4a.png)

Click this to pass through to the virtual machine.
Then go to th enextork settings page inside your UbuntuVM.  You should see a USB Ethernet Option which you can turn on
![image](https://user-images.githubusercontent.com/227565/67645094-45e33800-f8ec-11e9-90cb-bf1ef78489fa.png)

Click settings and go to the IPv4 section.  Click "Manual" IPv4 metod and set address and netmask to 192.168.0.1 and 255.255.255.0 respectively

![image](https://user-images.githubusercontent.com/227565/67645117-63180680-f8ec-11e9-9472-1d2f95b99eab.png)

Click apply

You should now be able to ping your beaglebone black at 192.168.0.2.  If not, try disconnecting and reconnecting the USB device from the virtual machine and retry.

Once you are able to ping successfully, you can use ssh to login to the system.

# Connecting through serial terminal
If you aren't able to connect through network successfully, you can also connect through the TTL serial port connection.  This requires a TTL to serial converter like [this one](https://www.sparkfun.com/products/12977) which can be connected to the serial debug header as shown in [this section of the reference manual](https://github.com/beagleboard/beaglebone-black/wiki/System-Reference-Manual#figure-54-serial-debug-header).  Use a terminal emulation program like [Tera Term](https://ttssh2.osdn.jp/index.html.en) on Windows or minicom on Linux to connect with 115200 8,n,1 connection parameters.
