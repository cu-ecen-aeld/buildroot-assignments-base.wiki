For this step you will need an sdcard reader, either a USB version or one on your computer.

## Linux Instructions
If you have a USB card reader or are using a physical linux machine with sdcard slot, you can write your image directly to the card using dd like this:
```
sudo dd if=buildroot/output/images/sdcard.img of=/dev/sdX conv=fdatasync bs=1M
```
where /dev/sdX is replaced with the [a-z] value of the device listed in your system log when you insert your sdcard.  Be very careful with this command, if you choose the wrong device you could corrupt your root filesystem partition.
 * Be sure to use the the /dev/sd[a-z] without the partition reference like /dev/sd[a-z]1.  The 1 references the first partition.  Boot won't work if you dd to the partition since you need to write the boot sector on the first block of the card.
The `conv=fdatasync` argument ensures the command will wait for all data to be written to the SDCard.  You could also use the `sync` command from the command prompt after the dd completes.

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

