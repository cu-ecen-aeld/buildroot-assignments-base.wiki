# X-CLIENT REQUIREMENTS:

To add X-client and X-apps to Raspberry pi one needs to follow the following steps:-These steps help you add headless applications that can be accessed from X-Server

* In sshd_config file in /etc/sshd_config you need to enable X11-port forwarding, change X11DisplayOffset to 10 and allow X11 local host
`#X11Forwarding yes`
`#X11DisplayOffset 10`
`#X11UseLocalhost yes`
* To add x-apps,make menuconfig in buildroot and include X-applications from target packages ->graphic libraries->X.org Windows system->X11R7 Applications and include applications like xeyes, xediit, xclock, xterm.
* Different applications have different dependencies. Xedit and Xterm application need graphic support in X-server for bitmaps. so make sure you include xbitmaps located in target packages ->graphic libraries->X.org Windows system->X11R7 other data.


# X-SERVER REQUIREMENTS:

To add X-server to buildroot for raspberry pi one needs to add different packages and include graphic libraries as follows:-
* make sure you have the latest buildroot which supports x11 packages and protocol

In your buildroot directory in terminal after doing make menuconfig follow the steps below:-

Toolchain —>
* [X] Enable WCHAR support
* [X] Enable C++ support

![Toolchain](https://github.com/cu-ecen-5013/final-project-Maitreyee2095/blob/main/screenshots/WhatsApp%20Image%202021-05-03%20at%209.01.48%20PM.jpeg)


* To enable X-server add:
Target Packages —>
Graphic libraries and applications (graphic/text) —>
* [X] X.org X Window System —>

![X window system](https://github.com/cu-ecen-5013/final-project-Maitreyee2095/blob/main/screenshots/WhatsApp%20Image%202021-05-03%20at%209.02.40%20PM.jpeg)


X Window System server type  —>
* [X] X window System server version (1.20.9)
* [X] Modular X.org

![X-server](https://github.com/cu-ecen-5013/final-project-Maitreyee2095/blob/main/screenshots/WhatsApp%20Image%202021-05-03%20at%209.03.27%20PM.jpeg)

X11 Libraries the default work fine for minimal purpose

You can add any applications you want You can get more info on what each application does at https://packages.gentoo.org/categories/x11-apps

X11R7 Applications ->
* [X] bitmap
* [X] editres
* [X] rgb
* [X] sessreg
* [X] setxkbmap
* [X] showfont
* [X] twm
* [X] xauth

![Applications](https://github.com/cu-ecen-5013/final-project-Maitreyee2095/blob/main/screenshots/WhatsApp%20Image%202021-05-03%20at%209.04.01%20PM.jpeg)

X11R7 Drivers ->
* [X] xf86-input-keyboard
* [X] xf86-input-mouse
* [X] xf86-video-cirrus
* [X] xf86-video-fbdev
* [X] xf86-video-i28
* [X] xf86-video-nv
* [X] xf86-video-vesa
![Drivers](https://github.com/cu-ecen-5013/final-project-Maitreyee2095/blob/main/screenshots/WhatsApp%20Image%202021-05-03%20at%209.07.14%20PM.jpeg)


X11R7 other data ->
* [X] xbitmaps
![Other data](https://github.com/cu-ecen-5013/final-project-Maitreyee2095/blob/main/screenshots/WhatsApp%20Image%202021-05-03%20at%209.04.33%20PM.jpeg)

To add support for different fonts include package LIBERATION which can be found in 

Target Packages ->fonts, cursors ,icons ,sounds and themes -> LIBERATION(free fonts)

Other important packages to be added are:-

Target Packages ->
* [X] SDL
* [X] SDL framebuffer console video driver
* [X] xterm

![SDL](https://github.com/cu-ecen-5013/final-project-Maitreyee2095/blob/main/screenshots/WhatsApp%20Image%202021-05-03%20at%209.08.05%20PM.jpeg)
TO include graphic drivers in kernel  on raspberry pi use

`$ make linux-menuconfig`

Device Drivers ->Graphics support ->Frame buffer support->

* [X]Support for frame buffer devices
* [X]BCM2708 frame buffer support
* [X]Solomon SSD1307 frame buffer support
* [X]Raspberry pi Sense HAT frame buffer

These are really important things that we need for running xserver.

After enabling these and building the system you might have to delete two files from /etc/init.d that would be:-
1) S40xorgsupport.
2)S90xdm.

At the end the config file in buildroot should see something like this :- https://github.com/cu-ecen-5013/final-project-Maitreyee2095/blob/main/base_external/configs/aesd_rpi_defconfig

Final Output :- 

![X-server](https://github.com/cu-ecen-5013/final-project-Maitreyee2095/blob/main/screenshots/115942356-238d9480-a467-11eb-93e4-d80659c852e3.jpg)

![X-server1](https://github.com/cu-ecen-5013/final-project-Maitreyee2095/blob/main/screenshots/WhatsApp%20Image%202021-04-24%20at%202.04.13%20PM.jpeg)


### BeagleBoneBlack X11 support

Following the same steps as mentioned above for Raspberry Pi will work for BeagleBoneBlack. NOTE: Make sure to use the defconfig called **beaglebone_qt5_defconfig** in the shared.sh file.

Some deviations-

1. In 'X11R7 Drivers' section, for best compatibility, enable all the drivers in this category.
2. In the 'other important packages' section, include only the xterm package.
3. Skip the 'graphic drivers' section entirely. beaglebone_qt5_defconfig will include the necessary graphic/framebuffer drivers.


The hdmi display may go to sleep if inactive for a long time. To disable sleep, do the following-

1. Go to /etc/X11/xorg.conf.d/ and create a new file named 10-time.conf 
 
(Sometimes xorg.conf.d directory might be present in /usr/share/X11/ directory.)

2. Paste the below contents in that file and re-run **startx**.
```
Section "ServerLayout"
    Identifier "ServerLayout0"
    Option "BlankTime"   "0"
    Option "StandbyTime" "0"
    Option "SuspendTime" "0"
    Option "OffTime"     "0"
EndSection
```