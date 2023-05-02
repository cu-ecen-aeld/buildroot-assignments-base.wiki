This wiki link will help in integrating audio playback on Buildroot.
Target board: Raspberry Pi 3B+
1. Locate the firmware config file in buildroot's defconfig file as shown below:
![image](https://user-images.githubusercontent.com/112534481/235556380-7c11ff02-2b88-4506-9e7b-d0ba671e9824.png)
Add below overlays to the board's boot config file located at <Base_Directory>/buildroot/board/raspberrypi3/config_3.txt
dtparam=i2s=on
dtoverlay=hifiberry-dac
dtoverlay=i2s-mmap

NOTE: If BR2_PACKAGE_RPI_FIRMWARE_CONFIG_FILE package is not present in defconfig file, then make use of "make menuconfig" in buildroot folder and add the package by specifying the path highlighted in the image shown above.

2. In buildroot folder, run "make menuconfig" and enable all the ALSA (Advanced Linux Sound Architecture) drivers required for audio.
"make menuconfig" --> "Target Packages" --> "Audio and video applications" --> "alsa_utils"
![image](https://user-images.githubusercontent.com/112534481/235557077-54e3d4ae-e441-437f-84a9-80008c0c34ed.png)
Recommendation is to enable all the supported tools inside alsa-utils. But if required, you can only enable required tools.

3. run save-config.sh and ensure the below packages are added in defconfig file as shown below:
![image](https://user-images.githubusercontent.com/112534481/235557542-bd2ca51e-9f1d-4ba2-8f3a-63c4d9d560ad.png)

4. 
