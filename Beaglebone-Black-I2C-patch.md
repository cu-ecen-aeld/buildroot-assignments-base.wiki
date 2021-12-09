1. create a new repo in github
2. after default build, upload buildroot/output/build/linux-custom/arch/arm/boot/dts/am335x-bone-common.dtsi into the new repo, this will gives a copy of old am335x-bone-common.dtsi file
3. modify the local am335x-bone-common.dtsi file based on your need
4. git commit -m "any message"
5. git format-patch -1, this will create the patch file
6. !!! DON'T PUSH THE MODIFIED FILE TO GITHUB !!!
7. change the following lines in patch file:


| Line#        | Before Modified           | After Modified  |
| ------------- |-------------| -----|
| 7 | buildroot/output/build/linux-custom/arch/arm/boot/dts/am335x-bone-common.dtsi | arch/arm/boot/dts/am335x-bone-common.dtsi |
| 10      | diff --git a/buildroot/output/build/linux-custom/arch/arm/boot/dts/am335x-bone-common.dtsi b/arch/arm/boot/dts/am335x-bone-common.dtsi      |   diff --git a/arch/arm/boot/dts/am335x-bone-common.dtsi b/arch/arm/boot/dts/am335x-bone-common.dtsi |
| 12 | --- a/buildroot/output/build/linux-custom/arch/arm/boot/dts/am335x-bone-common.dtsi      |    --- a/arch/arm/boot/dts/am335x-bone-common.dtsi |
| 13 | +++ b/buildroot/output/build/linux-custom/arch/arm/boot/dts/am335x-bone-common.dtsi      |    +++ b/arch/arm/boot/dts/am335x-bone-common.dtsi |

8. Following the steps here
https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Beagle-Bone-Black-Devicetree-Hardware-Support
check if buildroot/output/build/linux-custom/arch/arm/boot/dts/am335x-bone-common.dtsi get modified.
9. This patch file is working with buildroot 2021.08.1
https://github.com/cu-ecen-aeld/final-project-dazong-chen/blob/master/final_buildroot/base_external/patches/linux/0001-patch.patch
![i2c_dev](https://github.com/cu-ecen-aeld/final-project-dazong-chen/blob/master/sprint3/i2c.jpg)