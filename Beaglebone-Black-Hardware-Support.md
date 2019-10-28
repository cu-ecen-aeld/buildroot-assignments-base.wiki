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
2. Make the changes to support Beaglebone Black as shown in [this merge request](https://github.com/cu-ecen-5013/buildroot-assignments-base/pulls).  If you are in sync with the master branch you can use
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
![beaglebone_black_overview](https://github.com/beagleboard/beaglebone-black/wiki/media/image29.jpg)
See [this section](https://github.com/beagleboard/beaglebone-black/wiki/System-Reference-Manual#432-key-components) for a hardware overview of key components