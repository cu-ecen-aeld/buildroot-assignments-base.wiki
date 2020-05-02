[CAN Bus Info](https://en.wikipedia.org/wiki/CAN_bus)  
[Standard Data Frame](http://rs232-rs485.blogspot.com/2009/11/can-bus-message-frames-standard-data.html)

Acronyms  
BBB - Beagle Bone Black Development Board  
CAN - Controller Area Network  
DTS - Device Tree Source  
OS - Operating System  

Tested on Buildroot release 2019.05  
See the pull request at:  
&nbsp;&nbsp;https://github.com/cu-ecen-5013/buildroot-assignments-base/pull/19  

# DTS patch
[TI Pin Mux Tool](http://www.ti.com/tool/PINMUXTOOL)  
[TI Pin Mux Tool - Training Video](https://training.ti.com/pinmux-v4-cloud)  
[Example DTS Patch](https://github.com/MohitRane8/buildroot-assignments-base/blob/hw-beaglebone-black-uart/base_external/patches/linux/0001-Added-UART-1-4-and-5-support-for-BeagleBone-Black.patch)  
[CAN DTS Example](http://www.embedded-things.com/bbb/enable-canbus-on-the-beaglebone-black/)  
The TI Pin Mux Tool was used to generate reference pin mappings for the CAN ports.  The pins that were mapped for the CAN ports were chosen because the pins were routed to the P9 header on the BBB.  The tool generated a .dtsi file.  The pin mappings from the file were then incorporated into the BBB file:  
&nbsp;&nbsp;am335x-bone-common.dtsi  
  
The patch was generated from a diff of the changes with and without the CAN port pin mappings.  The patch includes disabling the I2C2 port because it overlaps with can0.  The patch enables can0 and can1.  
&nbsp;&nbsp;base_external/patches/0001-am335x-bone-common.dtsi.patch  
  
Add the external patches directory to the global patch directories.  Use a space to separate directories.  
_make menuconfig_  
_Build options -> global patch directories ../base_external/patches_  
Note: There is a conflict with can0 and i2c2, so i2c2 pins are disabled.
  
# CAN driver included in the kernel 
[TI CAN Driver Guide](https://processors.wiki.ti.com/index.php/AM335X_DCAN_Driver_Guide#Files )  
_make linux-menuconfig_  
_Networking support -> CAN bus subsystem support -> CAN Device Drivers -> Bosch C_CAN/D_CAN devices -> Generic Platform Bus based C_CAN/D_CAN_  
  
# CAN tool included in the kernel  
_make menuconfig_  
_Target packages -> Networking applications -> can-utils_  
  
The ip application is a link to busybox.  This version of ip does not set the CAN interface bitrate correctly.  A different ip application is available in iproute2 that works with the CAN interface.  Add the iproute2 to the build.  
_make menuconfig_  
_Target packages -> Networking applications -> iproute2_  

# CAN bus diagram for connecting the ports   
![CAN Bus](https://github.com/cu-ecen-5013/final-project-rmuchmore/blob/master/BBB_CAN_BUS.jpg)   
  
# Verify Devices are present in OS
The CAN port memory mapped registers are located here:  
&nbsp;&nbsp;can0 - 0x481CC000  
&nbsp;&nbsp;can1 - 0x481D0000  
  
On the target, the CAN devices are listed in:  
/sys/devices/platform/ocp  
&nbsp;&nbsp;481cc000.can  
&nbsp;&nbsp;481d0000.can  
  
Verify CAN pin mux settings:  
&nbsp;&nbsp;devmem 0x44E10978 - CAN0 TX  
&nbsp;&nbsp;devmem 0x44E1097C - CAN0 RX  
&nbsp;&nbsp;devmem 0x44E10980 - CAN1 TX  
&nbsp;&nbsp;devmem 0x44E10984 - CAN1 RX  
  
The kernel modules are in:  
&nbsp;&nbsp;/sys/module/can/lib/modules/4.14.40/kernel/drivers/net/can/c_can  
  
# Scripts for bringing up the interface at boot
Mastering Embedded Linux Programming - Buildroot init scripts
base_external/rootfs_overlay_beaglebone  
&nbsp;&nbsp;etc/init.d/S39canmodules  
&nbsp;&nbsp;etc/network/interface - added can0 and can1  
&nbsp;&nbsp;sbin/can_load  
&nbsp;&nbsp;sbin/can_unload  

Kernel messages at boot:  
Starting can  
[    2.880626] can: controller area network core (rev 20170425 abi 9)  
[    2.887615] NET: Registered protocol family 29  
[    2.906246] can: raw protocol (rev 20170425)  
[    2.931092] CAN device driver interface  
[    2.965653] c_can_platform 481cc000.can: c_can_platform device registered (regs=fa1cc000, irq=36)  
[    2.977425] c_can_platform 481d0000.can: c_can_platform device registered (regs=fa1d0000, irq=37)  
  
# How to use to CAN tools to verify individual CAN port operation 
This test does not require anything to be connected to the CAN port.  The CAN TX pin does transmit data.  The CAN TX pin can be viewed on an oscilloscope to verify operation.   
  
Put the CAN port in loopback mode:  
_ifconfig can1 down_  
_ip link set can1 type can loopback on_  
_ifconfig can1 up_  
  
In one terminal run candump to receive data:  
_candump can1_  
  
In another terminal run cansend to transmit data:  
_cansend can1 01F#1122334455667788_  

Show can port settings:  
_ip --detail link show can1_  

Show can port status:  
_ifconfig can1_  

# How to use to CAN tools to verify CAN bus operation    
This test requires both CAN ports be connected together via CAN transceivers as shown in the diagram above.  
  
In one terminal run candump to receive data:  
_candump can1_  
  
In another terminal run cansend to transmit data:  
_cansend can0 01F#1122334455667788_  