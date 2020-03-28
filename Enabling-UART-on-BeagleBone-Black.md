**(This content was last tested on Buildroot release 2019.05)**

See the pull request at https://github.com/cu-ecen-5013/buildroot-assignments-base/pull/4 which shows the steps to enable UART 1, 4 and 5 on BeagleBone Black running bare Linux built using Buildroot as described below.

Similar steps should work for enabling I2C and SPI (it has not been tested).

### **Step 1:**

* Create a directory `patches` in `base_external` directory.
* Modify your buildroot configuration to set `BR2_GLOBAL_PATCH_DIR` to  `../base_external/patches` directory. (References for adding project specific patches: [#1](https://buildroot.org/downloads/manual/manual.html#customize-patches) and [#2](https://stackoverflow.com/questions/6382986/how-to-apply-patches-to-a-package-in-buildroot/44340608#44340608).)
* Save configuration using `save_config.sh` present in project root directory.

### **Step 2:**

Create a directory `linux` in `base_external/patches` and place [this patch](https://github.com/MohitRane8/buildroot-assignments-base/blob/hw-beaglebone-black-uart/base_external/patches/linux/0001-Added-UART-1-4-and-5-support-for-BeagleBone-Black.patch) in it.

(This is a modified version of the [original patch](https://groups.google.com/forum/#!topic/linux.kernel/kwYvQJjJWpg).
Refer to the [pinout](https://www.mathworks.com/help/supportpkg/beagleboneio/ug/beaglebone_black_pinmap.png), [P8](https://vadl.github.io/images/bbb/P8Header.png) and [P9](https://vadl.github.io/images/bbb/P9Header.png) headers of BBB for content.)

### **Step 3:**

Go into buildroot directory and run the following commands in order:
1. `sudo make linux-dirclean`
1. `sudo make linux-patch`

### **Step 4:**

Run `build.sh` present in project root directory.

### **Proof:**

Before application of patch:
![](https://github.com/MohitRane8/buildroot-assignments-base/blob/hw-beaglebone-black-uart/before_uart.PNG)

After application of patch:
![](https://github.com/MohitRane8/buildroot-assignments-base/blob/hw-beaglebone-black-uart/after_uart.PNG)

### **Other References:**

* [Pin Mux settings on Beaglebone](https://web.archive.org/web/20161217175507/http://wind.cs.purdue.edu/doc/beaglebone_ubuntu.html)
* [TI Device Tree Overview](http://www.deyisupport.com/cfs-file.ashx/__key/communityserver-discussions-components-files/25/7635.Device-Tree-Overview.pdf)
* [Changing hardware parameters on BeagleBone Black](http://aut.elektro.dtu.dk/staff/sh/rsewiki/BBB_guide_101v3.pdf)
* [git format-patch](https://git-scm.com/docs/git-format-patch)
