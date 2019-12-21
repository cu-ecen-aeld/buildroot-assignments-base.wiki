# Overview

This page describes how to setup Docker on Buildroot.  A working example for Raspberry Pi can be found at [this pull request](https://github.com/cu-ecen-5013/buildroot-assignments-base/pull/3)

# Implementation Steps

* Add docker components to your image
  * docker-engine
    * Requires changing toolchain from rpi default to glibc
  * docker-cli
  * ca-certificate
    * Docker daemon requires ssl certificates to fetch images from docker-hub.
  * ntp
    * docker daemon will give an error due to the date set as Jan 1, 1970, 00:00:00. This package helps avoid setting the date every time on start-up.
  * bash
    * require bash shell to run the check-config.sh mentioned in the following steps
* Increase default rootfs size
  * 128M default for RPI is too small for docker components. 500M is sufficient, but since there will be multiple images downloaded to the system memory, 1024M will be suitable for that purpose. Also, in case you intend to run python applications in your containers, set the rootfs size greater than 1024MB as python dependencies take up a lot of memory.
* Boot new sdcard image on target
* scp docker-engine check-config.sh script corresponding to the docker-engine version to look for missing kernel configurations (see build/docker-engine*/contrib/check-config.sh) <br/>
If you get an error saying "cannot find kernel config", make sure you have access enabled to .config through /proc/config.gz" (IKCONFIG_PROC) in make linux-menuconfig, and use modprobe configs to load the modules.
On running check-config.sh.
* Modify buildroot to use a custom kernel configuration file and set path to your base external (suggestion: ../base_external/configs/aesd_*platform*_linux_defconfig)
* Save default configs using ./save_config.sh
* Commit modified configuration files for baseline
* Use buildroot linux-menuconfig to enable kernel configurations found by check-config.sh.
<br/>If you face an error related to cgroupfs, add [this script](https://github.com/tianon/cgroupfs-mount/blob/master/cgroupfs-mount) to run on boot 
* Re-save modified configurations using ./save_config.sh
* Build with new kernel and test on hardware.