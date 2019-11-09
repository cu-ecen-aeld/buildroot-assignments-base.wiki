For this step you will need an sdcard reader, either a USB version or one on your computer.

## Linux Instructions
If you have a USB card reader or are using a physical linux machine with sdcard slot, you can write your image directly to the card using dd like this:
```
sudo dd if=buildroot/output/images/sdcard.img of=/dev/sdX bs=1M
```
where /dev/sdX is replaced with the device listed in your system log when you insert your sdcard.  Be very careful with this command, if you choose the wrong device you could corrupt your root filesystem partition.

## Windows Instructions
You can use [Rufus](https://rufus.ie/) on Windows to transfer the sdcard.img file to your sdcard.

* Start by removing any partitions on the sdcard using diskpart from the command line.  This may not be necessary but I've found in some cases rufus returns errors when attempting to remove partitions on disk.
  * Find the device in disk management, start diskpart.exe, then use commands:
```
select disk X
clean
exit
```
where X is the disk number of the disk as shown in disk management.  Here's an example of how disk management should look when a 30 GB flash drive Disk1 has partition information removed:
![image](https://user-images.githubusercontent.com/227565/67644856-98bbf000-f8ea-11e9-9f0d-766dcf6d9a8d.png)

* Next select the sdcard.img file you build with buildroot and click "Start" to start the partition step
![image](https://user-images.githubusercontent.com/227565/67644885-c99c2500-f8ea-11e9-8e4d-f52e845ca7e0.png)
* Click OK at the warning steps about delting the partition after double checking that you've selected the correct device.

# Booting from SDcard
1. Insert the programmed sdcard into the card reader on the BeagleBone Black.
2. Ensure the BeagleBone Black is powered off (reset is not enough)
3. Follow the instructions in [this link](https://github.com/beagleboard/beaglebone-black/wiki/System-Reference-Manual#67_Boot_Configuration) to select MMC0 (microSD) boot by holding down the "Boot Switch" as shown in the hardware diagram at [this link](https://github.com/beagleboard/beaglebone-black/wiki/System-Reference-Manual#431-connectors-leds-and-switches) while applying power.  Note that you should apply power at this step, reset is not enough to force boot from sdcard.
