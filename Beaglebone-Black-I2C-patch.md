1. create a new repo in github
2. upload buildroot/output/build/linux-custom/arch/arm/boot/dts/am335x-bone-common.dtsi into the repo, this will gives a copy of old am335x-bone-common.dtsi file
3. modify the local am335x-bone-common.dtsi file based on your need
4. git commit -m "any message"
5. git format-patch -1, this will create the patch file
6. !!! DON'T PUSH THE MODIFIED FILE TO GITHUB !!!
7. change the following line:\
|Line # | Before Modified | After Modified |   
| ---------------- | --------------- | --------------- |  
| 10 | buildroot/output/build/linux-custom/arch/arm/boot/dts/am335x-bone-common.dtsi | arch/arm/boot/dts/am335x-bone-common.dtsi |

Colons can be used to align columns.

| Line#        | Before Modified           | After Modified  |
| ------------- |:-------------:| -----:|
| 10      | buildroot/output/build/linux-custom/arch/arm/boot/dts/am335x-bone-common.dtsi | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

There must be at least 3 dashes separating each header cell.
The outer pipes (|) are optional, and you don't need to make the 
raw Markdown line up prettily. You can also use inline Markdown.

Markdown | Less | Pretty
--- | --- | ---
*Still* | `renders` | **nicely**
1 | 2 | 3


diff --git a/buildroot/output/build/linux-custom/arch/arm/boot/dts/am335x-bone-common.dtsi
b/arch/arm/boot/dts/am335x-bone-common.dtsi
-> diff --git a/arch/arm/boot/dts/am335x-bone-common.dtsi
b/arch/arm/boot/dts/am335x-bone-common.dtsi

--- a/buildroot/output/build/linux-custom/arch/arm/boot/dts/am335x-bone-common.dtsi
+++ b/buildroot/output/build/linux-custom/arch/arm/boot/dts/am335x-bone-common.dtsi
-> --- a/arch/arm/boot/dts/am335x-bone-common.dtsi
+++ b/arch/arm/boot/dts/am335x-bone-common.dtsi

Following the steps here
https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Beagle-Bone-Black-Devicetree-Hardware-Support
check if buildroot/output/build/linux-custom/arch/arm/boot/dts/am335x-bone-common.dtsi get modified.
This patch file is working with buildroot 2021.08.1
https://github.com/cu-ecen-aeld/final-project-dazong-chen/blob/master/final_buildroot/base_external/patches/linux/0001-new.patch