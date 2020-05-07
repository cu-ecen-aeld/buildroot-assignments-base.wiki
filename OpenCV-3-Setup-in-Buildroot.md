# OpenCV in Buildroot
[Pull Request Link](https://github.com/cu-ecen-5013/buildroot-assignments-base/pull/20)
<br/>
## Overview
This is a guide to setup OpenCV 3 on Raspberry Pi 4, but also can be generalize to other platform.
<br/>

## Requirement
### Hardware Requirement
1. Raspberry Pi 4
2. Keyboard
3. UVC camera (I used Logitech C270 webcam)
4. Display (Optional, you can view image directly on Raspberry Pi)
### Build Environment Requirement
Ubuntu 16.04 or +

## Setup Instruction

### Repository setup
```
git clone https://github.com/chwe3468/buildroot-assignments-base
cd buildroot-assignments-base
git checkout hw-rpi-br-opencv-2020.02
```         
* If you are using the platform and camera specified above. Please use the instruction below:
1. Run build.sh the first time to git clone buildroot submodule and to import aesd_rpi_defconfig to buildroot
2. Go to [Linux-menuconfig: Camera Driver](#linux-menuconfig-camera-driver) section to make changes to linux kernel configuration.
3. Run build.sh the second time to build buildroot image
4. Go straight to [Test Your Image](#Test-Your-Image) section. <br/>
* If plan to use other platform or hardware, please follow the instruction below. <br/>
1. Run the following command remove current aesd_rpi_defconfig(so that you can set up you own from scratch)
```
rm base_external/configs/aesd_rpi_defconfig
```
2. Go to **Buildroot Setup** Section to start configuring your own buildroot

### Buildroot Setup
#### Basic Buildroot Setup
Buildroot Setup(I used 2020.02, feel free to use any newer version. Make sure the version you select has buildroot/configs/raspberrypi4_defconfig or other Raspberry Pi hardware you want to use):

```
git clone git://git.buildroot.net/buildroot
cd buildroot
checkout 2020.02
cd ..
```

Now runs build.sh the first time to import raspberrypi4_defconfig to buildroot. Also run save_config.sh
to save the .config file to base_external/configs/aesd_def_config

```
./build.sh
./save_config.sh
```
Now the basic setup is finish. Lets jumps into the configuration change to the defconfig. 
```
cd buildroot
make menuconfig
```
#### Menuconfig: System Config, Image, Toolchain
First we need to change the C library we used to glibc, because most of the packages we will use are only supported by glibc <br/>
`Toolchain -> C library -> glibc` <br/>

Optionally, you can change the password or name of the system <br/>
`System Configuration -> System Banner` <br/>
`System Configuration -> Root Password` <br/>
Now we need to enable root file system overlay, <br/>
System Configuration -> Root filesystem overlay directories
Enter ../base_external/rootfs_overlay and hit ok <br/>
 
Now go to  <br/>
`Filesystem image -> exact size` <br/>
Enter 500M, and hit OK, because the packages we will be installing are large. (500M is larger than what it requires)
#### Menuconfig: Graphics Driver
Before we enable Opencv Option. We need to have a graphic driver first. I select a software graphics driver for this. However, you might want to use hardware graphics driver if you want to. It is recommended to use this software driver to get the system to work first.  <br/>

Enable <br/>
`Target packages -> Graphic libraries and applications -> mesa3d`  <br/>
Also goes into mesa3d, and enable  <br/>
`Target packages -> Graphic libraries and applications -> mesa3d -> Gallium swrast driver` <br/>

Gallium swrast is the software graphics driver we used. Read more options about mesa drivers [mesa driver](https://www.mesa3d.org/systems.html) <br/>
Also enable support for OpenGL <br/>
`Target packages -> Graphic libraries and applications -> mesa3d -> OpenGL EGL` <br/>
`Target packages -> Graphic libraries and applications -> mesa3d -> OpenGL ES` <br/>
#### Menuconfig: OpenCV and its dependencies
Now the basic graphics driver is setup, we need to the dependent package required by OpenCV, which is documented on this page [OpenCV Requirement](https://docs.opencv.org/master/d7/d9f/tutorial_linux_install.html) <br/>
So what we need additionally are GTK, Python, ffmepg <br/>
For GTK, use libgtk3 <br/>
`Target packages -> libraries-> Graphics -> libgtk3`  <br/>
You will see Wayland backend is enabled by default, but they are not necessary since we won’t use its desktop GUI. Go ahead and disable it. <br/>

For python, I chose python3 <br/>
`Target packages -> Interpreter languages and scripting -> python3`  <br/>
For ffmpeg, it should be already enabled, located at <br/>
`Target packages -> Audio and video applications -> ffmepg`
Now, enable opencv3 <br/>
`Target packages -> libraries-> Graphics -> opencv3` <br/>

Now a basic OpenCV3 is set up. You might use OpenCV2 if you want to do everything in C language instead of C++. It it recommended to use C++. However, you will need more tweak to get your makefile to work later. <br/>

#### Menuconfig: Opencv modules
Now we need to add more modules to OpenCV3. I will recommend flann, highgui, imgcodecs, imgproc, videoio, jpeg20000, jpeg, png, ffmepg support, v4l support. These modules should fulfill your basic usage. You might want to add objdetect if you want to use it in the future. <br/>
					
`Target packages -> libraries-> Graphics -> opencv3 ->  flann` <br/>
`Target packages -> libraries-> Graphics -> opencv3 -> highgui` <br/>
`Target packages -> libraries-> Graphics -> opencv3 -> imgcodecs` <br/>
`Target packages -> libraries-> Graphics -> opencv3 -> imgproc` <br/>
`Target packages -> libraries-> Graphics -> opencv3 -> videoio` <br/>
`Target packages -> libraries-> Graphics -> opencv3 -> video` <br/>
`Target packages -> libraries-> Graphics -> opencv3 -> jpeg20000 ` <br/>
`Target packages -> libraries-> Graphics -> opencv3 -> jpeg` <br/>
`Target packages -> libraries-> Graphics -> opencv3 -> png` <br/>
`Target packages -> libraries-> Graphics -> opencv3 -> ffmepg support` <br/>
`Target packages -> libraries-> Graphics -> opencv3 -> v4l support` <br/>

#### Menuconfig: Other Supplemental Application
Now we can setup some useful graphics application for image/video viewing in command prompt. <br/>
For image viewing, I recommend fbv. You might also want to use fswebcam if you just want to get an image directly from /dev/video0  <br/>
`Target packages -> Graphic libraries and applications -> fbv`  <br/>
`Target packages -> Graphic libraries and applications -> fswebcam`  <br/>
For video capturing(not viewing), you can just use ffmpeg <br/>
For video viewing, I haven’t find anything in buildroot good for this. <br/>

Now we finish menuconfig <br/>

#### Linux-menuconfig: Camera Driver
We need to edit linux-menuconfig because (USB video class)UVC drvier for the Logitech webcam is not enabled by default <br/>
```
make linux-menuconfig
```
This should be a long process, make sure you have internet connection on your ubuntu machine.  <br/>

The following tweak is required for Logitech’s [UVC](https://www.kernel.org/doc/html/latest/media/v4l-drivers/uvcvideo.html) camera so far as I know. If you are going to use other camera from different vendor. Please enable your corresponding driver in linux-menuconfig. You can find your driver in [this link](https://www.kernel.org/doc/html/latest/media/v4l-drivers/cardlist.html), and look for the driver with the same USB ID. (or you can just enable all of them and have a larger image) <br/>
Once done go to <br/>
`Device Driver -> Multimedia support ` <br/>
Change the `<M>` to `<*>` by using space on your keyboard <br/>

`Device Driver -> Multimedia support -> Media USB Adapter -> USB Video Class (UVC)` <br/>
Change the `<M>` to `<*>` by using space on your keyboard <br/>

`Device Driver -> Multimedia support -> Media USB Adapter -> GSPCA based webcams` <br/>
Change the `<M>` to `<*>` by using space on your keyboard <br/>
For detail about GSPCA based webcams, go to [GSPCA](https://www.linuxtv.org/wiki/index.php/Gspca) <br/>


#### Build your Custom Image
After all these, you can build the system now. <br/>
```
make
```
<br/>

## Test Your Image
Once done, you can write your image to your SD card, connect keyboard and webcam to your and power it up<br/>

To run the example program<br/>
```
cd /home
./capture
```
An image called cap.png should be created in the /home. To view the image use <br/>
```
fbv cap.png
```

Alteranatively you can capture and view image with <br/>
```
fswebcam --save fswebcam_cap.jpeg
fbv fswebcam_cap.jpeg
```
For demo, this is the image I took: <br/>
The first image is the command I put
![command_line](https://github.com/chwe3468/buildroot-assignments-base/blob/hw-rpi-opencv-br-2020.02/demo_image/implementation_p1.jpg)
The second image is the image taken by my Raspberry Pi 4
![image](https://github.com/chwe3468/buildroot-assignments-base/blob/hw-rpi-opencv-br-2020.02/demo_image/implementation_p2.jpg)
<br/>

## Link to Application Code and Wifi setup
To find the source code and makefile for it please visit [aesd-cam](https://github.com/chwe3468/cu-ecen-5013-final-project-shared/tree/32a9be5954e85845a56c2677c7edd4f034909aa6/Chutao/aesd-cam) <br/>
<br/>
Optionally, you can enable WiFi on your Rasberry Pi module. Thanks to [this link] (https://blog.crysys.hu/2018/06/enabling-wifi-and-converting-the-raspberry-pi-into-a-wifi-ap)<br/>
You only need to follow the Enabling Wi-Fi section of the article. AP setting is not needed.<br/>

