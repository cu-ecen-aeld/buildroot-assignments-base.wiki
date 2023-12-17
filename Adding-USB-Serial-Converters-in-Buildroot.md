# Overview

As an alternative to configuring dedicated UART peripherals inside your hardware, you may wish to use a USB to serial converter instead.

This page outlines the steps to add support for a USB to serial converter to your buildroot image.

# Adding to your image

1. Determine which USB to serial device is in use for your hardware.  The manufacturer's page may be useful for this.  For the example device referenced below at [Configure USB Serial Driver for TI 3410/5052](https://stackoverflow.com/questions/66048818/how-to-configure-driver-in-buildroot-for-moxa-uport-1110-usb-serial-converter) the part is a TI 3410/5052.

2. Run `make menuconfig` from the buildroot directory.  Search for any packages relative to your target hardware using the `/` key and entering some relevant text.  In the case of the TI-3410/5052 there is a "Serial Firmware" package to add under the buildroot "Hardware Handling" sub-menu (refer the screenshot section).

3. Run `make linux-menuconfig` from the buildroot directory.  Search for "USB Serial Converter Support" using the `/` key and select it from the associated buildroot menu (probably under Device Drivers and USB Support).

# References
[Configure USB Serial Driver for TI 3410/5052](https://stackoverflow.com/questions/66048818/how-to-configure-driver-in-buildroot-for-moxa-uport-1110-usb-serial-converter)

[USB Serial Converter Support](https://www.kernelconfig.io/config_usb_serial?q=&kernelversion=5.10.202&arch=x86)

# Screenshots

Screenshot to enable USB TI 3410/5052 Serial Firmware under **Target Packages -> Hardware Handling -> Firmware -> USB to Serial Firmware** in buildroot 2022.02.X configuration

![image](https://github.com/cu-ecen-aeld/buildroot-assignments-base/assets/123559646/13cc81f3-5342-4491-93e7-ae33ddb0bba7)

Screenshot to enable USB Serial Converter Support under **Device Drivers -> USB Support** in linux/arm64 5.10.92 Kernel Configuration

![image](https://github.com/cu-ecen-aeld/buildroot-assignments-base/assets/123559646/f255d114-91ad-471a-8b5f-8b4955055518)


