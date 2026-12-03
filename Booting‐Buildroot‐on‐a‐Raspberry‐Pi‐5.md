# Booting Buildroot on a Raspberry Pi 5

Buildroot's stock `raspberrypi5_defconfig` builds an image that does not boot on Raspberry Pi 5 boards with the newer BCM2712 **D0** chip. One configuration option fixes it.

## The problem

The Pi 5 is sold with two versions of its main chip: the original BCM2712 (stepping C1) and the newer BCM2712 D0. The 2 GB boards have the D0 chip, and so do the hardware revision 1.1 boards with 4 GB and 8 GB.

On a D0 board the firmware needs one extra file on the boot partition: `overlays/bcm2712d0.dtbo`. Buildroot's `raspberrypi5_defconfig` turns the overlays off:

```
# BR2_PACKAGE_RPI_FIRMWARE_INSTALL_DTB_OVERLAYS is not set
```

So the SD card has no `overlays` folder, and a D0 board never starts Linux from it. A C1 board boots the same card.

## The fix

In `make menuconfig`: Target packages, Hardware handling, Firmware, rpi-firmware, **Install DTB overlays**. Or put this in your defconfig:

```
BR2_PACKAGE_RPI_FIRMWARE_INSTALL_DTB_OVERLAYS=y
```

Rebuild and flash. Nothing else needs to change. The overlays add 362 files and under 1 MB to the 32 MB boot partition.

## Check your board and your card

On a running Pi (Raspberry Pi OS is fine):

```
cat /proc/cpuinfo | grep Revision
```

Codes ending in `170` (Rev 1.0) have the older chip. Codes ending in `171` (Rev 1.1), which includes every 2 GB board, have D0. The [revision code table](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#raspberry-pi-revision-codes) explains the rest of the code.

To check a card without a board, look at the boot partition on your PC. If there is no `overlays` folder with `bcm2712d0.dtbo` in it, a D0 board will not boot from that card.

## Upstream patch

The fix was sent to the Buildroot mailing list on 2026-12-02: [[PATCH RESEND] configs/raspberrypi5: install the DTB overlays](https://lists.buildroot.org/pipermail/buildroot/2026-December/817808.html). It is not merged yet, so until it is, set the option yourself. The bug report is Buildroot [issue #59](https://gitlab.com/buildroot.org/buildroot/-/issues/59).

The option defaults to `y`, so the patch only removes the line that turns it off:

```diff
--- a/configs/raspberrypi5_defconfig
+++ b/configs/raspberrypi5_defconfig
@@ -20,7 +20,6 @@ BR2_PACKAGE_XZ=y
 BR2_PACKAGE_RPI_FIRMWARE=y
 BR2_PACKAGE_RPI_FIRMWARE_CONFIG_FILE="board/raspberrypi5/config_5.txt"
 BR2_PACKAGE_RPI_FIRMWARE_CMDLINE_FILE="board/raspberrypi5/cmdline_5.txt"
-# BR2_PACKAGE_RPI_FIRMWARE_INSTALL_DTB_OVERLAYS is not set
 BR2_PACKAGE_KMOD=y
 BR2_PACKAGE_KMOD_TOOLS=y
 BR2_TARGET_ROOTFS_EXT2=y
```

Tested with Buildroot 2026.02.3 on a Pi 5 Rev 1.1 (4 GB, revision code `c04171`). Not tested on a C1 board.

Background and test results: [the same page in the project wiki](https://github.com/cu-ecen-aeld/final-project-sawa9885/wiki/Booting-Buildroot-on-a-Raspberry-Pi-5), from the [Raspberry Pi 5 LoRaWAN gateway](https://github.com/cu-ecen-aeld/final-project-sawa9885/wiki/Project-Overview) final project.
