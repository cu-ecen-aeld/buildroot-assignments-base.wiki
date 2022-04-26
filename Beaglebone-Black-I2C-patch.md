Beaglebone Black has 3 I2C buses available. Out of these 3, I2C-0 is used internally for some onboard components (HDMI, EEPROM, etc). You can test this by running `i2cdetect -r -y 0`. It isn't brought out to any pins on the expansion header.
I2C-1 and I2C-2 buses are available and can be used after adding the I2C [patch](https://github.com/cu-ecen-aeld/final-project-Anshul-99/blob/b92e133479e07fbcd3fef906639e29fedf9bbf48/base_external/patches/linux/i2c1.patch). Although I2C-2 bus is visible after adding `i2c-tools` package to the kernel, the bus isn't mapped to the expansion port by default. This prevents it from being used unless the patch has been added to modify the device tree overlay.
The I2C-2 bus is by default assigned to be used for the [capes](https://elinux.org/Beagleboard:BeagleBone_Capes) in the device overlay tree. You can check this in am335x-bone-common.dtsi [file](https://github.com/beagleboard/linux/blob/4.19.79-ti-r30/arch/arm/boot/dts/am335x-bone-common.dtsi). If you aren't using capes, then you can use either of the I2C-1 and I2C-2 buses

You can use the following steps to generate your own patch for I2C if needed. These steps will also work for generating the patch for other peripherals but the modifications to am335x-bone-common.dtsi will vary depending on the application. 

1. Create a new temporary repo in github. The am335x-bone-common.dtsi is present in the buildroot/output directory and it's also present in .gitignore. 
2. Build a working kernel image. The packages present in the image won't affect the patch. Ensure that buildroot/output/build/linux-custom/arch/arm/boot/dts/am335x-bone-common.dtsi file is present in your local repo. Push arch/arm/boot/dts/am335x-bone-common.dtsi on the new temporary repo. This will create a copy of this file that we will use to generate a patch. 
3. Modify the local am335x-bone-common.dtsi file based on your need. 
4. `git commit -m "any message"` 
5. !!! DON'T PUSH THE MODIFIED FILE TO GITHUB !!!
6. Make modifications to the am335x-bone-common.dtsi
7. Go to the location on am335x-bone-common.dtsi file in the local files of the temporary repo and enter `git diff -u am335x-bone-common.dtsi>patchfile_name.patch`. This should generate a patch in the same directory with the name patchfile_name.patch. 

Currently the patch makes the following modifications to [am335x-bone-common.dtsi](https://github.com/beagleboard/linux/blob/4.19.79-ti-r30/arch/arm/boot/dts/am335x-bone-common.dtsi)

a. Uncomments the configuration for I2C-2 pins at lines 82-87. 
b. Uncomments the line that configures the pinout on P9 expansion port for I2C-2 bus at line 290
c. Adds configuration for I2C-1 bus.

8. Following the steps here
https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Beagle-Bone-Black-Devicetree-Hardware-Support
check if buildroot/output/build/linux-custom/arch/arm/boot/dts/am335x-bone-common.dtsi get modified.