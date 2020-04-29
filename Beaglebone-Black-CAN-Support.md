Tested on Buildroot release 2019.05  
See the pull request at:  
&nbsp;&nbsp;https://github.com/cu-ecen-5013/buildroot-assignments-base/pull/???  

# DTS patch
The patch enables can0 and can1.  
base_external/patches/0001-am335x-bone-common.dtsi.patch  
Add the patches directory to the global patch directories.  Use a space to separate directories.  
_make menuconfig  _
_Build options -> global patch directories ../base_external/patches  _
Note: There is a conflict with can0 and i2c2, so i2c2 pins are disabled.
  
# CAN driver includes in the kernel  
make linux-menuconfig  
Networking support -> CAN bus subsystem support -> CAN Device Drivers -> Bosch C_CAN/D_CAN devices -> Generic Platform Bus based C_CAN/D_CAN  
  
# CAN tool includes in the kernel  
make menuconfig  
Target packages -> Networking applications -> can-utils  
  
The ip application is a link to busybox.  This version of ip does not set the can interface bitrate correctly.  Need to use a different ip application.  Add iproute2 to the build.  
make menuconfig  
Target packages -> Networking applications -> iproute2  

# CAN bus diagram for connecting the ports   
  
# Scripts for bringing up the interface at boot
base_external/rootfs_overlay_beaglebone  
&nbsp;&nbsp;etc/init.d/S39canmodules  
&nbsp;&nbsp;etc/network/interface - added can0 and can1  
&nbsp;&nbsp;sbin/can_load  
&nbsp;&nbsp;sbin/can_unload  

# How to use to CAN tools to verify bus operation  
In one terminal run candump to receive data:  
candump can1  
In another terminal run cansend to transmit data:  
cansend can1 01F#1122334455667788  

Show can port settings:  
ip --detail link show can0  

Show can port status:  
ifconfig can0  