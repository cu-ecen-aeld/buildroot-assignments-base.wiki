For this step you will need an sdcard reader, either a USB version or one on your computer.

## Linux Instructions
### DD Utility: <br> 
If you have a USB card reader or are using a physical linux machine with sdcard slot, you can write your image directly to the card using dd like this:
```
sudo dd if=buildroot/output/images/sdcard.img of=/dev/sdX conv=fdatasync bs=1M
```
where /dev/sdX is replaced with the [a-z] value of the device listed in your system log when you insert your sdcard.  Be very careful with this command, if you choose the wrong device you could corrupt your root filesystem partition.
 * Be sure to use the the /dev/sd[a-z] without the partition reference like /dev/sd[a-z]1.  The 1 references the first partition.  Boot won't work if you dd to the partition since you need to write the boot sector on the first block of the card.
The `conv=fdatasync` argument ensures the command will wait for all data to be written to the SDCard.  You could also use the `sync` command from the command prompt after the dd completes.

### BMAP Utility: <br> 
 * Motivation:<br>
To program an SD card with ``` foo.wic.bz2``` format BMAP tool is helpful.<br>
```foo -> core-image-base-raspberrypi3 ``` <br>
BMAP tool takes less arguments and easy to interpret.
 * Command format:<br>
Be sure to select, proper sd[x] (x is the relevant partition) partition before running following command.
Usually, sd[a] would be your windows partition when running the command from a virtual box.
```
sudo bmaptool copy path/to/image.wic.bz2 /dev/sd[b-z] 
```
 * Command usage example:<br>
In the root of your build repo execute the following command:
```
sudo bmaptool copy build/tmp/deploy/images/raspberrypi3/core-image-base-raspberrypi3.wic.bz2 /dev/sdb
```
 * Reference:<br>
http://manpages.ubuntu.com/manpages/trusty/man1/bmaptool.1.html

## Windows Instructions
### SCP utility: <br> 
* The instructions will only work if you are on the VPN or CU lab network.
* If you are using the **vSphere** platform for your development, you may not be able to use the DD utility.
* If you are facing issues with flashing the image, you can follow this alternate method of using SCP to transfer your SD card image from your **VMware** **Remote Console** to your host machine.

### On VMware remote console run :
1. Install ‘openssh-server’ to remotely access your machine’s terminal from another computer over a network<br>
 ```
sudo apt install openssh-server
```
2. Start the SSH server, allowing your machine to begin accepting SSH connections by using the command<br>
```
sudo systemctl start ssh
```
3. Run this command to show a list of your device's network interfaces. 
```
ip a
```

![Screenshot 2025-04-30 151609](https://github.com/user-attachments/assets/de6378fb-f517-4bd3-97a7-324343700a83)

4. The ‘ens160’ interface( in line number 2) displays the IPv4 address. In the line which starts “inet **10.224.78.18**/22 brd 10.224.79.255 scope global dynamic noprefixroute ens160” —your local IP address is **10.224.78.18**

### On your Windows PowerShell run:
1. Run the following command to use ‘scp ‘ to transfer the sdcard image from your Vsphere to your host machine. Verify your VMware ‘username’ (my username is ‘student’) , the path to your image, and the destination path to save the image on your host machine. The command format is “ scp<'space'>username@IP_address:path_to_sdcard_image<'space'> destination_path_on_host_machine"

```
scp student@10.224.78.18:/home/student/assignment-5-aysvarya-gopinath/buildroot/output/images/sdcard.img C:\Users\aysva\Downloads
```

![Screenshot 2025-04-30 153201](https://github.com/user-attachments/assets/652e7772-986a-45d1-8eca-1ba45ddf8232)

2. Enter the login password of VMware, and the  SD card image will be downloaded into your host machine at the desired location. Use RUFUS to flash the image into the sdard.

### On VMware remote console run :
1. After the SD card image is downloaded, stop the SSH in your VMware using the following command<br>
```
sudo systemctl stop ssh
```

### Rufus
You can use [Rufus](https://rufus.ie/) on Windows to transfer the sdcard.img file to your sdcard.


### Troubleshooting

If you see an error from rufus when attempting to write to your sdcard, you may need to remove any partitions on the sdcard using diskpart from the command line.

  * Find the device in disk management, start diskpart.exe in an adminstrator command prompt, then use commands:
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

