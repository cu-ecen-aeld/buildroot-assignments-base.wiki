# Details:
This wiki link will help in integrating audio playback on Buildroot.

# References:
https://github.com/cu-ecen-aeld/final-project-sachininja/tree/i2s-buildroot --> Buildroot commit. \
https://github.com/cu-ecen-aeld/final-project-dash6424 --> i2s package for buildroot. \
https://bytesnbits.co.uk/raspberry-pi-i2s-sound-output/  --> Details related to i2s, required packages and drivers.

# Steps:
Target board: Raspberry Pi 3B+
1. Locate the firmware config file in buildroot's defconfig file as shown below:

![image](https://user-images.githubusercontent.com/112534481/235556380-7c11ff02-2b88-4506-9e7b-d0ba671e9824.png)

Add below overlays to the board's boot config file located at <Base_Directory>/buildroot/board/raspberrypi3/config_3.txt

![image](https://user-images.githubusercontent.com/112534481/235560901-d8ae3912-b165-4fd7-a26e-ab5092314aef.png)

NOTE: If BR2_PACKAGE_RPI_FIRMWARE_CONFIG_FILE package is not present in defconfig file, then make use of "make menuconfig" in buildroot folder and add the package by specifying the path highlighted in the image shown above.

2. In buildroot folder, run "make menuconfig" and enable all the ALSA (Advanced Linux Sound Architecture) drivers required for audio.
"make menuconfig" --> "Target Packages" --> "Audio and video applications" --> "alsa_utils"

![image](https://user-images.githubusercontent.com/112534481/235557077-54e3d4ae-e441-437f-84a9-80008c0c34ed.png)

Recommendation is to enable all the supported tools inside alsa-utils. But if required, you can only enable required tools.

3. run save-config.sh and ensure the below packages are added in defconfig file as shown below:

![image](https://user-images.githubusercontent.com/112534481/235557542-bd2ca51e-9f1d-4ba2-8f3a-63c4d9d560ad.png)

4. Below modules are required to run audio on buildroot image:
    snd_soc_pcm5102a\
    snd_soc_rpi_simple_soundcard\
    snd_soc_bcm2835_i2s\
To add them, modprobe manually once the buildroot image is flashed or automate it by adding these changes as part of a start stop script as shown below:

![image](https://user-images.githubusercontent.com/112534481/235559260-f12026e5-6943-42a2-b965-48cc35577f33.png)

To add rootfs overlay, follow below approach:

Create a directory at : <Base_directory>/base_external/rootfs_overlay/etc/init.d
Add a new script with the details mentioned in above snapshot.
Ensure BR2_ROOTFS_OVERLAY package is enabled in defconfig file with the path created in above step.

![image](https://user-images.githubusercontent.com/112534481/235559744-df674704-27f6-43ac-b984-1676828b0e12.png)

If not enabled, run "make menuconfig" in buildroot folder and enable the package with the path as shown below:
"make menuconfig" --> "System Configuration"

![image](https://user-images.githubusercontent.com/112534481/235560696-b4c7b5f5-c7e3-44e0-b53c-4fbc72b92c5f.png)

5. Add a new package: <Base_Directory>/base_external/package/i2s_package
Refer to github link: https://github.com/cu-ecen-aeld/final-project-dash6424

6. Run save-config.sh and enable the i2s_package in "make menuconfig"

7. Clean build the buildroot image and flash it on rpi

8. Verify that the audio soundcard is loaded in rpi by running aplay -L command. It should output as shown below:

![image](https://user-images.githubusercontent.com/112534481/235561960-82c36dd7-80ab-4a69-9952-aa17402ce578.png)

This ensures that the audio related packages and overlays are present and working.

9. Follow the i2s pin configuration to connect the i2s pins to HW codec
or
connect the speaker to audio jack and run below command:
"aplay <audio_file.wav>"

10. Enjoy the music on your devboard! :)
