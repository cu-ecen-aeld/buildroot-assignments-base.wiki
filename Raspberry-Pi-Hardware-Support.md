# AESD RPi Buildroot Instructions

This page includes notes about setting up Raspberry Pi hardware using AESD buildroot assignments.
## Buildroot Configuration

Follow the instructions in [Setting up Buildroot for Hardware Builds](Setting-up-Buildroot-for-Hardware-Builds) using the instructions below for step 2.

2. Make the changes to support Raspberry Pi as shown in [this merge request](https://github.com/cu-ecen-5013/buildroot-assignments-base/pull/2).  If you are in sync with the master branch you can use
```
git fetch buildroot-assignments-base
git merge buildroot-assignments-base/hw-rpi
```
to merge in the changes. (where `buildroot-assignments-base` is the git remote corresponding to this repository)  If not in sync, you can copy the changes in manually based on referencing the merge request.

By default in buildroot-assignments-base/hw-rpi, the Raspberry Pi 3 target is selected.

## Configuration Changes and Buildroot Branches

Several of the configurations in the `base_external/configs` directory shown in the pull request linked above are specific to the buildroot commit you are using for your build.  When using a different buildroot commit than the one referenced in the linked PR above, or to switching buildroot branches to try other versions of buildroot you must:
1. Delete the content of `base_external/configs`.
2. Clean your buildroot subdirectory using the `clean.sh` script used with your buildroot assignments (which performs distclean)
3. Re-run the build to generate a new configuration using the default config.

Any customizations made to the config.txt must also be re-applied.  See the page at https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Support for further details.


# Hardware Overview for Rpi 3
![RPi3 Pinout](https://docs.microsoft.com/en-us/windows/iot-core/media/pinmappingsrpi/rp2_pinout.png)

![Hardware overview](https://www.cnx-software.com/wp-content/uploads/2016/02/Raspberry_Pi_3_Large.jpg)
# Hardware Overview for Rpi ZeroW
![RPiZeroW Pinout](https://raw.githubusercontent.com/SeeedDocument/Raspberry-Pi-Zero-W/master/img/Raspberry-Pi-Zero-W/Raspberry-Pi-Zero-W-c.jpg)

![RPiZeroW Overview](https://blog.seeedstudio.com/wp-content/uploads/2019/10/r4.png)

# Flashing to external SDCard

See instructions in [Flashing Images to SD Card](Flashing-Images-to-SDCard) for details.

# Booting from SDcard

Insert the SDcard into your Raspberry Pi, and power it up. Your new system
should come up now and start command line utility as that of qemu

# Connecting to the device

You have several options to connect to the terminal on the device.  Many will use SSH server, such as the dropbear installation we used in previous assignments, to interact with hardware.

## Connecting through Keyboard and Monitor
_Note: Raspberry Pi ZeroW uses Mini HDMI and Micro USB ports_<br>
The easiest option is to connect via HDMI monitor and USB keyboard to use the terminal.  This can be especially useful to find the IP address assigned to the system.  Use`ip addr` after logging in to find the IP address you can use with SSH to login and/or transfer files to the system.

## Connecting through Ethernet
_Note: Raspberry Pi ZeroW does not have an ethernet port_<br>
If you boot with the Ethernet port connected to a router, the device should obtain an address via DHCP. However, it might not be obvious which address is asigned until you can login via some other means.  If you are connected to a local router you can use the router status page to find the device labeled "buildroot" and the corresponding IP address.  You can also use a network scanning application like [Angry IP](https://angryip.org/download/#windows) to list the IP addresses on your current network.  You can look for an IP address which responds to ping when connected, then drops off when you unplug the network cable the device.