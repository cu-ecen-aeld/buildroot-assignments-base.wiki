### Table of Contents
<!-- TOC -->
- [Devices](#devices)
    - [SPI Devices](#spi-devices)
    - [SPI](#spi)
    - [I2C](#i2c)
    - [UART](#uart)
- [USB and Ethernet](#usb-and-ethernet)
<!-- /TOC -->

# Devices
See [this page](https://www.raspberrypi.org/documentation/configuration/device-tree.md) for a device tree overview describing how device trees are used with Rasbperry Pi, including modifications to config.txt.

If you are having trouble with device detection, you may want to try adding the dtc utility to your image for troubleshooting purposes, then using command
```
dtc -I fs -O dts /sys/firmware/devicetree/base
```
on a running system to obtain information about the current devicetree.

The `compatible` field can be used to figure out which driver is associated with the hardware you want to use.  Searching the linux kernel source for this string will show you which driver references it in their match function.  You can find a nice tutorial about this at [this link](http://xillybus.com/tutorials/device-tree-zynq-3).

Changes to config.txt can be performed either by accessing the first partition of the sdcard from another system, or you can mount the partition on a running system like this:
```
mkdir -p /tmp/mnt/p1
mount /dev/mmcblk0p1 /tmp/mnt/p1
```
You'll need to reboot after changing config.txt.

You should ultimately deploy config.txt changes with your buildroot project source code through a custom config.txt file

## Buildroot Build-Time Config.txt Customization

Recent builds of buildroot (2022.02.x and later, after [this commit](https://github.com/buildroot/buildroot/commit/689b9ac439ab7b507c8982b6102bddf59d03efbf)) allow you to customize the location and content of your config.txt file.  Previous builds used a customization of post build script to customize which was modified for the reasons described in the commit linked above.

To customize a config.txt for your platform at image build time:
1. Copy the `buildroot/board/raspberrypi/config_X.txt` from the buildroot directory corresponding to the buildroot branch you are building into your base_external directory in a path such as `base_external/configs/`, where `X` corresponds to the specific buildroot platform you are targeting (for instance `config_3.txt` for raspberry pi 3.)  You can find the default config.txt file for your default target by examining the setting for `BR2_PACKAGE_RPI_FIRMWARE_CONFIG_FILE` in the associated defconfig file at [buildroot/configs](https://github.com/buildroot/buildroot/blob/master/configs) (see the name matching
2. Make a commit with the configuration unmodified so you can easily track the changes you make to this file.
3. Make modifications to the config.txt file to support the hardware you are configuring and commit with a descriptive message describing the change.
4. Use `make menuconfig` in the buildroot subdirectory to set `BR2_PACKAGE_RPI_FIRMWARE_CONFIG_FILE` to the full path to your configuration file

### Changing Buildroot Branches

When changing buildroot branches, the content of the default `config.txt` file may change, requiring you to re-apply your changes.

You must kick off a clean build to setup initial configuration changes.  See https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Support#configuration-changes-and-buildroot-branches for the procedure to re-build after changing the buildroot branch.

Then, to re-apply your changes to the config.txt file on a new branch, If you've made modifications in the method described above, you may simply:
1. Copy the updated `config.txt` from the buildroot repository to your base_external directory, and make a commit with the default content of the file.
2. Re-apply your modification commit from step 3 above using `git cherry-pick <commit hash corresponding to your config.txt file change>` and fix any merge issues.

## SPI Devices


This section was last tested on Buildroot release 2019.05

You need to enable SPI in the device overlay by adding this line to config.txt:
```
dtparam=spi=on
```
and reboot.  

After completing this step you should notice that your device tree shown with dtc looks like this:
```
                spi@7e204000 {
                        compatible = "brcm,bcm2835-spi";
                        clocks = < 0x08 0x14 >;
                        status = "okay";
```
instead of this:
```
                spi@7e204000 {
                        compatible = "brcm,bcm2835-spi";
                        clocks = < 0x08 0x14 >;
                        status = "disabled";
```
You then must load the associated drivers for the SPI controller and SPI devices:
```
                spi@7e204000 {
                        compatible = "brcm,bcm2835-spi";
...
                        spidev@1 {
                                compatible = "spidev";
```
which can be done with:
```
modprobe spi_bcm2835
modprobe spidev
```
where the "brcm,bcm2835-spi" string matches the [spi_bcm2835 driver](https://github.com/raspberrypi/linux/blob/5eeff139ea9135db6e01a58ef613338f1d0899d8/drivers/spi/spi-bcm2835.c#L797).
You should make module loading automatic as a part of your custom software startup scripts.


## SPI

### Enable SPI using post-image.sh
Here is the [pull request](https://github.com/cu-ecen-5013/buildroot-assignments-base/pull/21)

After running your build.sh once, you would see that a post-image.sh script would be located at `buildroot/board/raspberrypi3/post-image.sh`
Copy the post-image.sh script inside the base_external folder. The post-image.sh script should only consists of the below code snippet inside the case structure. Remove all the other switch cases. Do not delete the post-image.sh script at `buildroot/board/raspberrypi3/post-image.sh`.  
Your post-image.sh script inside the base_external directory should look like [this](https://github.com/cu-ecen-5013/buildroot-assignments-base/blob/hw-rpi-enable-spi-post-image/base_external/post-image.sh).

```

--SPI
		--add-SPI)
		if ! grep -qE '^dtparam=spi=on' "${BINARIES_DIR}/rpi-firmware/config.txt"; then
			cat << __EOF__ >> "${BINARIES_DIR}/rpi-firmware/config.txt"
--enable SPi
dtparam=spi=on
__EOF__
		fi
		;;
```

**OR**

Include the [post-image.sh script](https://github.com/cu-ecen-5013/buildroot-assignments-base/blob/hw-rpi-enable-spi-post-image/base_external/post-image.sh) in the base_external folder or create a post-image.sh script in the base_external folder which has the exact contents of [this script](https://github.com/cu-ecen-5013/buildroot-assignments-base/blob/hw-rpi-enable-spi-post-image/base_external/post-image.sh).


The post-image.sh script is also present in the base_external directory, so we need to include it in menuconfig as a customized script, as shown below:   
 * Go to buildroot folder   
 *  type `make menuconfig` on the terminal from the current directory  
 *  Move into **_System configuration_**  
 *  Add the path for post-image.sh relative to buildroot directory i.e `board/raspberrypi3/post-image.sh ../base_external/post-image.sh` under **_custom scripts to run after creating filesystem images_**.  
    _NOTE_: `board/raspberrypi3/post-image.sh` should already be present.  
 *  Add arguments `--add-pi3-miniuart-bt-overlay --add-SPI` under _**Extra arguments passed to custom scripts**_.  
    _NOTE_: `--add-pi3-miniuart-bt-overlay` should already be present. Do not delete the argument `--add-pi3-miniuart-bt-overlay`. Deleting it would lead to a non-working USB keyboard.

It should look like the image as shown below:

![](https://github.com/cu-ecen-5013/buildroot-assignments-base/blob/hw-rpi-enable-spi-post-image/screenshots/spi_make_menuconfig.PNG)  
  
 *  In addition to the above modifications, some additional packages needs to be added for SPI:  
 *  Move into **_Target Packges_** -> **_Hardware Handling_** -> then enable `spi-tools`  
 *  Move into **_Target Packges_** -> **_Debugging, Profiling and Benchmark_** -> then enable `spidev_test`  

Run `save_config.sh` to save the changes made above in `base_external/configs/aesd_rpi_defconfig`.  
Verify the above changes by checking the file `aesd_rpi_defconfig` in `base_external/configs` folder.  
It should have the fields as shown in the image below in addition to `BR2_PACKAGE_SPI_TOOLS=y` and `BR2_PACKAGE_SPIDEV_TEST=y`:  

![](https://github.com/cu-ecen-5013/buildroot-assignments-base/blob/hw-rpi-enable-spi-post-image/screenshots/spi_defconfig.PNG)  

Making the above changes and then running `build.sh` will change the file at `/output/images/rpi-firmware/config.txt` to include `dtparam=spi=on`   
Verify the change in this file after running build.sh, this will make sure that SPI driver is included in /dev.  
  
After successful build, flash _**sdcard.img**_ found at `buildroot/output/images` and insert into the RPI.  
On the console enter:  
```  
modprobe spi-bcm2835  
modprobe spidev  
```  
to insert the modules. Other way round would be to create a [startup script](https://github.com/cu-ecen-5013/buildroot-assignments-base/blob/hw-rpi-enable-spi-post-image/base_external/rootfs_overlay/etc/init.d/S99lddmodules) to insert the required modules at boot up.  


## I2C

### Enable I2C using post_image.sh

Here is the [pull request](https://github.com/cu-ecen-5013/buildroot-assignments-base/pull/22)

After running your build.sh once, you would see that a post-image.sh script would be located at `buildroot/board/raspberrypi3/post-image.sh`
Copy the post-image.sh script inside the base_external folder. The post-image.sh script should only consists of the below code snippet inside the case structure. Remove all the other switch cases. Do not delete the post-image.sh script at `buildroot/board/raspberrypi3/post-image.sh`.  
Your post-image.sh script inside the base_external directory should look like [this](https://github.com/cu-ecen-5013/buildroot-assignments-base/blob/hw-rpi-enable-i2c-post-image/base_external/post-image.sh).
  
  
```
--I2C
		--add-I2C)
		if ! grep -qE '^dtparam=i2c_arm=on' "${BINARIES_DIR}/rpi-firmware/config.txt"; then
			cat << __EOF__ >> "${BINARIES_DIR}/rpi-firmware/config.txt"
--enable I2C
dtparam=i2c_arm=on
__EOF__
		fi
		;;
```
  
  
**OR**

Include the [post-image.sh script](https://github.com/cu-ecen-5013/buildroot-assignments-base/blob/hw-rpi-enable-i2c-post-image/base_external/post-image.sh) in the base_external folder or create a post-image.sh script in the base_external folder which has the exact contents of [this script](https://github.com/cu-ecen-5013/buildroot-assignments-base/blob/hw-rpi-enable-i2c-post-image/base_external/post-image.sh).


The post-image.sh script is also present in the base_external directory, so we need to include it in menuconfig as a customized script, as shown below:   
 *  Go to buildroot folder   
 *  type `make menuconfig` on the terminal from the current directory  
 *  Move into **_System configuration_**  
 *  Add the path for post-image.sh relative to buildroot directory i.e `board/raspberrypi3/post-image.sh ../base_external/post-image.sh` under **_custom scripts to run after creating filesystem images_**.  
    _NOTE_: `board/raspberrypi3/post-image.sh` should already be present.  
 *  Add arguments `--add-pi3-miniuart-bt-overlay --add-I2C` under _**Extra arguments passed to custom scripts**_.  
    _NOTE_: `--add-pi3-miniuart-bt-overlay` should already be present. Do not delete the argument `--add-pi3-miniuart-bt-overlay`. Deleting it would lead to a non-working USB keyboard.

It should look like the image as shown below:  
  
![](https://github.com/cu-ecen-5013/buildroot-assignments-base/blob/hw-rpi-enable-i2c-post-image/screenshots/i2c_make_menuconfig.PNG)  
   
 *  In addition to the above modifications, some additional packages needs to be added for I2C:  
 *  Move into **_Target Packges_** -> then enable `Show packages that are also provided by busybox`  
 *  Move into **_Target Packges_** -> **_Hardware Handling_** -> then enable `i2c-tools`  
  
Run `save_config.sh` to save the changes made above in `base_external/configs/aesd_rpi_defconfig`.  
It should have the fields as shown in the image below in addition to `BR2_PACKAGE_BUSYBOX_SHOW_OTHERS=y` and `BR2_PACKAGE_I2C_TOOLS=y`:  

![](https://github.com/cu-ecen-5013/buildroot-assignments-base/blob/hw-rpi-enable-i2c-post-image/screenshots/i2c_defconfig.PNG)  

Copy config_3.txt from 'buildroot/board/raspberrypi3' to 'base_external/configs'. Copy dtparam=i2c_arm=on in this file.

In make menuconfig
Target packages --> Hardware handling --> Firmware
change 'Path to a file stored as boot/config' to "../base_external/configs/config_3.txt"
 
Run from buildroot
"make rpi-firmware-rebuild"

Verification:
In 'buildroot/output/images/rpi-firmware/config.txt'
Check if "dtparam=i2c_arm=on" is present
  
After successful build, flash _**sdcard.img**_ found at `buildroot/output/images` and insert into the RPI.  
On the console enter:  
```  
modprobe i2c-bcm2835  
modprobe i2c-dev  
```  
to insert the modules. Other way round would be to create a [startup script](https://github.com/cu-ecen-5013/buildroot-assignments-base/blob/hw-rpi-enable-i2c-post-image/base_external/rootfs_overlay/etc/init.d/S99lddmodules) to insert the required modules at boot up.  

See wiki page [here](https://github.com/cu-ecen-5013/final-project-modi-disha/wiki/i2c-troubleshooting) for an overview on i2c troubleshooting steps.

## UART
* Bluetooth complicates the serial port use on Raspberry Pi. By default, when Bluetooth is enabled the primary port is UART1 which is disabled by default so to enable it we assert `enable_uart=1` in `/boot/config.txt`. However, enabling UART1 has a disadvantage that is it causes the Pi to draw a lot more current. 

* So to enable UART0 and use Bluetooth we assert `dtoverlay=pi3-miniuart-bt` and `enable_uart=1` in `/boot/config.txt`. Reboot the pi and run the loopback test code, UART0 should now work successfully.

# USB and Ethernet
On some Raspberry Pi hardware (including Raspberry Pi 3B+), USB and Ethernet use a shared controller. This is important because it means that USB won't work if Ethernet is disabled at boot.

Normally on an RPi with Ethernet, /etc/network/interfaces would have an entry for enabling eth0 by default. If this interface is not needed, it could be beneficial to disable eth0 to improve boot time. However, because it shares the controller with USB, removing eth0 from interfaces causes USB to not work on boot. As an alternative, leaving eth0 enabled but with a static IP address is a good alternative; it still brings up the device, but does not wait for link/dhcp. An example is below.

```
auto eth0
iface eth0 inet static
  address 192.168.51.2
  netmask 255.255.255.0
  network 192.168.51.0
  broadcast 192.168.51.255
  gateway 192.168.51.1
  wait-delay 5
```