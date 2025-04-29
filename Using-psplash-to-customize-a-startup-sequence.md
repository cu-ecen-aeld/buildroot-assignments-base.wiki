# Overview

This page describes how to use a Buildroot package called PSPLASH to customize boot sequence and display a custom static image with a loading bar

# Implementation

The implementation is straightforward and just requires 3 main steps
 * Adding **psplash** from make menuconfig
 * Adding **psplash image** from make menuconfig (which specifies the path to your custom image)
 * A Simple script (boot script placed in /etc/init.d through a rootfs overlay) to draw the boot page

## Buildroot Modifications

* These packages can be found under make menuconfig and searching psplash (to initiate the search press "/")

![image](https://github.com/user-attachments/assets/6749a0cc-c790-4529-9285-f495e88e07b1)
* The path to source image can be added as below

![image](https://github.com/user-attachments/assets/99335521-c1e2-4eb8-89be-b66657be6304)

* It is recommended to do a clean specifically for psplash with

 
```
make psplash-dirclean 
```

* followed by 

```
make psplash  
``` 

* this avoids stale images from previous runs

## Startup Script 

* An example script is linked [here](https://github.com/cu-ecen-aeld/final-project-nasa7792/blob/main/base_external/rootfs_overlay/etc/init.d/S10bootsplash.sh).
* This script can be placed under /etc/init.d with the help of a rootfs overlay
* The command *psplash* draws the image on the screen
* Next the idea is to create an effect of a loading bar with the for loop and displaying a message on top of the loading bar.
* To control the progress bar we can use the command ```psplash-write "PROGRESS $i" ``` this sets the progress bar % as the current value of i
* To display a message above the progress lets say the current percentage we can use ```MSG Loading... $i%```
* Also the stop section of the script can have a different message to indicate reboot.

# Example

* After following above steps and burning the image on your sd card , you should see your custom image on boot like below


https://github.com/user-attachments/assets/9a385aa1-415d-420d-b12c-995f1a623d46



* To get a more cleaner boot experience and disabling boot time logs you can disable them by adding 'quiet' in the cmdline.txt file post burning the image on your sd card

```
root=/dev/mmcblk0p2 rootwait quiet console=tty1 console=ttyAMA0,115200
```

# References

* https://github.com/buildroot/buildroot/blob/master/package/psplash/Config.in
* The official technical chat groups of [buildroot](https://buildroot.org/support.html) are also a great resource