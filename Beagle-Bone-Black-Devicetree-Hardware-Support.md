**NOTE**: This version has been tested on Buildroot version **2019.05.x**. The I2C patch has been updated and tested for version **2021.02.x**

See the pull request at https://github.com/cu-ecen-5013/buildroot-assignments-base/pull/4 which shows the steps to enable UART 1, 4 and 5 on BeagleBone Black running bare Linux built using Buildroot as described below.

Also see the pull request at https://github.com/cu-ecen-5013/buildroot-assignments-base/pull/16 which shows the steps to enable I2C-1 on the Beaglebone Black running bare Linux builf using buildroot.

Updated I2C [patch](https://github.com/cu-ecen-aeld/final-project-Anshul-99/blob/b92e133479e07fbcd3fef906639e29fedf9bbf48/base_external/patches/linux/i2c1.patch) tested as of Buildroot version 2021.02.x

Check [link](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Beaglebone-Black-I2C-patch) on which I2C bus is available and can be used to interface sensors. 

Similar steps should work for enabling SPI(it has not been tested).

### **Step 1:**

* Create a directory `patches` in `base_external` directory.
* Modify your buildroot configuration with the command `make menuconfig` in buildroot directory to set `BR2_GLOBAL_PATCH_DIR` to  `../base_external/patches` directory. (References for adding project specific patches: [#1](https://buildroot.org/downloads/manual/manual.html#customize-patches) and [#2](https://stackoverflow.com/questions/6382986/how-to-apply-patches-to-a-package-in-buildroot/44340608#44340608).)
* Save configuration using `save_config.sh` present in project root directory.

### **Step 2:**
* For adding I2C support, enable busybox_show_others and I2C-tools in your buildroot configuration.(For SPI you enable SPI tools and SPIdev).
* Save this configuration using 'save_config.sh'.

### **Step 3:**

Create a directory `linux` in `base_external/patches'
* For adding UART support, place [this patch](https://github.com/cu-ecen-5013/buildroot-assignments-base/blob/hw-beaglebone-black-uart/base_external/patches/linux/0001-Added-UART-1-4-and-5-support-for-BeagleBone-Black.patch) in it.
* For adding I2C-1 support, place [this patch](https://github.com/cu-ecen-5013/final-project-madhukararora/blob/master/base_external/patches/linux/i2c1.patch) in the same directory.


(The UART patch above is a modified version of the [original patch](https://groups.google.com/forum/#!topic/linux.kernel/kwYvQJjJWpg).
Refer to the [pinout](https://www.mathworks.com/help/supportpkg/beagleboneio/ug/beaglebone_black_pinmap.png), [P8](https://vadl.github.io/images/bbb/P8Header.png) and [P9](https://vadl.github.io/images/bbb/P9Header.png) headers of BBB for content. The I2C patch is done in a similar manner as the UART patch but also referring to this [overlay](https://github.com/victronenergy/venus/wiki/bbb-i2c-(rtc-and-eeprom)).)

### **Step 4:**

Go into buildroot directory and run the following commands in order:
1. `make linux-dirclean`
1. `make linux-patch`

### **Step 5:**

Run `build.sh` present in project root directory.

### **Proof:**

**For UART:**

Before application of patch:
![](https://github.com/MohitRane8/buildroot-assignments-base/blob/hw-beaglebone-black-uart/before_uart.PNG)

After application of patch:
![](https://github.com/MohitRane8/buildroot-assignments-base/blob/hw-beaglebone-black-uart/after_uart.PNG)

**For I2C:**


Before application of patch:
 
![Before_I2C_1](https://github.com/cu-ecen-5013/final-project-akshita-bhasin/blob/master/wiki_images/before_i2c.png)

After application of patch:

![After_I2C_1](https://github.com/cu-ecen-5013/final-project-akshita-bhasin/blob/master/wiki_images/i2c_after.png)

**Testing the I2C bus:**

You can use [i2c detect commands](https://www.abelectronics.co.uk/kb/article/1092/i2c-part-3---i-c-tools-in-linux) if you wish to test the working of the I2C bus before executing the userspace application code. These commands have been tested after installing i2c-tools package. 
Not all I2C buses can be used to interface with sensors. Check [link](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Beaglebone-Black-I2C-patch) to see which buses can be used. 

### **Other References:**

* [Pin Mux settings on Beaglebone](https://web.archive.org/web/20161217175507/http://wind.cs.purdue.edu/doc/beaglebone_ubuntu.html)
* [TI Device Tree Overview](http://www.deyisupport.com/cfs-file.ashx/__key/communityserver-discussions-components-files/25/7635.Device-Tree-Overview.pdf)
* [Changing hardware parameters on BeagleBone Black](http://aut.elektro.dtu.dk/staff/sh/rsewiki/BBB_guide_101v3.pdf)
* [git format-patch](https://git-scm.com/docs/git-format-patch)
* [I2C-1 Overlay](https://stackoverflow.com/questions/33549211/how-to-add-i2c-devices-on-the-beaglebone-black-using-device-tree-overlays)