# Introduction

This wiki page will help you build on from our Stereo VisionPi project. We will go through the steps to interface a Logitech C270 camera to RaspberryPi 3B+ via USB and will focus on easily configuring the camera calibration parameters for the stereo system and image rectification. At last, you'll see how to run the entire project smoothly.

# Implementation Steps
## Camera Interfacing and Running it on Buildroot


* Research and understand the V4L2 driver for the Camera device. Take a look at these links: [Video for Linux API](https://linuxtv.org/downloads/v4l-dvb-apis-new/userspace-api/v4l/v4l2.html), [Linux Kernel Documentation](https://www.kernel.org/doc/html/v4.9/media/kapi/v4l2-intro.html) and [Wiki Page](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/V4L2-Drivers-for-Camera-interfacing)
* Check if your Camera driver is working fine on Raspbian OS first before moving into Buildroot build system.
* Once you have the application code running on Raspbian OS, it should be fairly simple to make it work on Buildroot.
* Push your application code onto a Github Repository.
* Clone the basic Buildroot repo from [here](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Setting-up-Buildroot-for-Hardware-Builds)
* Do the Buildroot Hardware Support steps for RPi as given [here](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Support)
* Enter buildroot folder by `cd buildroot`
* Do `make menuconfig`
* Select `toolchain > C library > glibc`
* Run `save-config.sh` in main root repo.
* In the `base_external\package` folder create a new folder `aesd-project`.
* Create two new files `Config.in` and `aesd-project.mk`. Refer this [commit](https://github.com/cu-ecen-aeld/final-project-SwathiVenkatachalam/tree/main/base_external/package/aesd-project)
Note: Update the Application Code link and commit version in the .mk file.
* Make changes to `base_external` files: `Config.in`, `external.desc` and external.mk` to match the changes made above. Refer this [commit](https://github.com/cu-ecen-aeld/final-project-SwathiVenkatachalam/commit/6c8266c102e936f326df1e07e510011a49ab09a3)
* Add the aesd-project package in menu config and save configuration.
* Build `./build.sh`
* After flashing on RPi, login with credentials.
* You can see the camera package loaded on Buildroot. 
* Just run code on buildroot now to capture and store frames.


## Configuring camera calibration parameters for the stereo system and image rectification
For camera calibration, we use the calibrate.py script to calculate the camera matrix and the distortion parameters.
A few sample images are provided for the checkerboard pattern in the (image_set_0)[https://github.com/cu-ecen-aeld/final-project-KapureCUB/tree/master/image_set_0] folder. 
Follow the instruction below to calculate the camera matrix

`git clone https://github.com/cu-ecen-aeld/final-project-KapureCUB/tree/master`

`cd final-project-KapureCUB/image_set_0`

`python3 calibrate.py`


You can change the images present in this folder to be replace with your own image set and perform the calibration. The script return the camera parameters and distortion parameters in the output. 
You can also change the frame parameters on line 7 of the calibrate.py script

## Building Application Code
Using the above parameters, a stereo vision depth map could be performed by following the steps below
1. Change the below values in accordance to the values you got from the camera calibration
![image](https://github.com/cu-ecen-aeld/final-project-SwathiVenkatachalam/assets/143363823/93d2f948-9b99-45af-a076-c2cd161dbcff)

2. Run the server code by modifying the server ip in the socket_server.py 
- go to your terminal on your host pc and type `ipconfig` on windows or `ifconfig` on linux
- check the ipv4 address of you host and update this ip in you socket_server.py script on line 16
- run this code on your host 

`python3 socket_server.py`

3. Run the client application in Raspberry pi
- In the `/root` directory on your raspi, change the ip address of the server to bind same as the host on line 30 `serverAddress`
- run the python script 

`python3 capture.py`

- This will perform the stereo vision calculations on the cameras and send 3 images to the server which are the rectified right, rectified left and depth image

Pre-requisites:

* Powerup the RaspberryPi.
* Modify the SSID and password in wpa_supplicant.conf in base_externeal -> rootfs_overlay -> etc folder, to match your WiFi network.
* Connect the HDMI monitor and keyboard via the ports in RaspberryPi for a clear visual experience.
* Connect 2 Logitech C270 web camera via USB to the RaspberryPi 3B+.

Perform the steps given below to build the application code:

* Clone this repository by using the command given below:

`git clone https://github.com/cu-ecen-aeld/final-project-SwathiVenkatachalam.git`

* Clean, Build and Run the code by running the following commands:

`cd final-project-SwathiVenkatachalam`

`cd buildroot`

`make distclean`

`cd ..`

`./build.sh`

Note: Check if the image has been created in the buildroot/output/images/sdcard.img

* Flash the image onto the RPi using Rufus Software
Note: Insert SD card, select image and run.

* Reboot RPi after inserting SD card.
* If you have the HDMI monitor connected you should see the RaspberryPi booted up. Login to Buildroot using username and password. 
* Run ifup wlan0 to turn on Wifi. It will automatically get connected to the SSID mentioned in the config file. 
* Check if frame capture is successful by running `./capture` to store the captured 30 frames. 
* Congratulations! Now you have the basic set up for running the Stereo Vision Application. 


# Future Ideas
* Use Gstreamer to stream video.
* Calculate actual distance of object from camera.

# References
[Code Base](https://github.com/cu-ecen-aeld/final-project-SwathiVenkatachalam)

