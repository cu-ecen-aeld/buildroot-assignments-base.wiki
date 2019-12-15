**(This content was last tested on Buildroot release 2019.05)**

Following are the steps to enable UART 1, 4 and 5 on BeagleBone Black running bare Linux built using Buildroot.

Similar steps should work for enabling I2C and SPI (it has not been tested).

### **Step 1:**

Open am335x-bone-common.dtsi file located at the path:
`buildroot/output/build/linux*/arch/arm/boot/dts/`

### **Step 2:**

In `&am33xx_pinmux`, below `uart0_pins` block (from line 102), add the following lines of code:


(See [this patch](https://groups.google.com/forum/#!topic/linux.kernel/kwYvQJjJWpg) and refer to the [pinout](https://www.mathworks.com/help/supportpkg/beagleboneio/ug/beaglebone_black_pinmap.png), [P8](https://vadl.github.io/images/bbb/P8Header.png) and [P9](https://vadl.github.io/images/bbb/P9Header.png) headers of BBB for content.)
```
    uart1_pins: pinmux_uart1_pins {
        pinctrl-single,pins = <
            AM33XX_IOPAD(0x980, PIN_INPUT_PULLUP | MUX_MODE0)   /* uart1_rxd.uart1_rxd */
            AM33XX_IOPAD(0x984, PIN_OUTPUT_PULLDOWN | MUX_MODE0)    /* uart1_txd.uart1_txd */
        >;
    };

    uart4_pins: pinmux_uart4_pins {
        pinctrl-single,pins = <
            AM33XX_IOPAD(0x870, PIN_INPUT_PULLUP | MUX_MODE6)   /* gpmc_wait0.uart4_rxd */
            AM33XX_IOPAD(0x874, PIN_OUTPUT_PULLDOWN | MUX_MODE6)    /* gpmc_wpn.uart4_txd */
        >;  
    };  

    uart5_pins: pinmux_uart5_pins {
        pinctrl-single,pins = <
            AM33XX_IOPAD(0x8c4, PIN_INPUT_PULLUP | MUX_MODE4)   /* lcd_data9.uart5_rxd */
            AM33XX_IOPAD(0x8c0, PIN_OUTPUT_PULLDOWN | MUX_MODE4)    /* lcd_data8.uart5_txd */
        >;
    };
```
Then add the following lines after `&uart0` block (from line 219):
```
&uart1 {
    pinctrl-names = "default";
    pinctrl-0 = <&uart1_pins>;

    status = "okay";
};

&uart4 {
    pinctrl-names = "default";
    pinctrl-0 = <&uart4_pins>;

    status = "okay";
};

&uart5 {
    pinctrl-names = "default";
    pinctrl-0 = <&uart5_pins>;

    status = "okay";
};
```
Save the file.

### **Step 3:**

Remove the following files:

* `am335x-boneblack.dtb` from `buildroot/output/build/linux*/arch/arm/boot/dts/` and `buildroot/output/images/`.
* `.stamp_built` and `.stamp_configured` from `buildroot/output/build/linux*/`.

### **Step 4:**

Run `build.sh` present in project root directory.

### **Proof:**

dmesg can be checked on BeagleBone Black to confirm the activation of UART.
![](https://github.com/cu-ecen-5013/final-project-assignment-MohitRane8/blob/master/wiki_images/proof.png)
ttyO1, ttyO4 and ttyO5 will now be visible in /dev/.

### **Other References:**

* [Pin Mux settings on Beaglebone](http://wind.cs.purdue.edu/doc/beaglebone_ubuntu.html)
* [TI Device Tree Overview](http://www.deyisupport.com/cfs-file.ashx/__key/communityserver-discussions-components-files/25/7635.Device-Tree-Overview.pdf)
* [Changing hardware parameters on BeagleBone Black](http://aut.elektro.dtu.dk/staff/sh/rsewiki/BBB_guide_101v3.pdf)
* [Buildroot Manual](https://buildroot.org/downloads/manual/manual.html)
