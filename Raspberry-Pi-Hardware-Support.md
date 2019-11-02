# AESD RPi Buildroot Instructions

This page includes notes about setting up Raspberry Pi hardware using AESD buildroot assignments.
## Buildroot Configuration
1. Ensure your build scripts `build.sh`, `save_config.sh` and `shared.sh` are up to date with the versions in the [master branch](https://github.com/cu-ecen-5013/buildroot-assignments-base/tree/master).  If you are in sync with the master branch you can use:
```
git remote add buildroot-base https://github.com/cu-ecen-5013/buildroot-assignments-base.git
git fetch buildroot-base 
git merge buildroot-base/master
```
to merge in the changes.  If not, you can copy the content of your scripts manually.

2. Make the changes to support Raspberry Pi as shown in [this merge request](https://github.com/cu-ecen-5013/buildroot-assignments-base/pull/2).  If you are in sync with the master branch you can use
```
git fetch buildroot-base
git merge buildroot-base/hw-rpi
```
to merge in the changes.  If not in sync, you can copy the changes in manually based on referencing the merge request.

3. Run `clean.sh` and then `build.sh` to remove your buildroot/.config file and generate a new one based on the rpi configuration file.

4. Make any changes to the buildroot configuration necessary using `make menuconfig` in the buildroot directory to pull in your base external packages, enable dropbear and any other necessary packages, and change the root password.

5. Save configuration using `save_config.sh`

6. Run `build.sh` to build the project.  

# Hardware Overview for Rpi 3
![RPi3 Pinout](https://docs.microsoft.com/en-us/windows/iot-core/media/pinmappingsrpi/rp2_pinout.png)

![Hardware overview](https://www.cnx-software.com/wp-content/uploads/2016/02/Raspberry_Pi_3_Large.jpg)

# Flashing to external SDCard
## Linux Instructions
Once the build process is finished you will have an image called "sdcard.img"
in the output/images/ directory.

Copy the bootable "sdcard.img" onto an SD card with "dd":

  $ sudo dd if=output/images/sdcard.img of=/dev/sdX

Insert the SDcard into your Raspberry Pi, and power it up. Your new system
should come up now and start command line utility as that of qemu

