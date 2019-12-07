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

You should ultimately deploy config.txt changes with your buildroot project source code through a custom post-build step.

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