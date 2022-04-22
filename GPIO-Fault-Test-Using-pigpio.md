# Overview

pigpio is a C library for the Raspberry Pi which allows control of the GPIO. This page describes how pigpio library can be exploited to test Raspberry Pi gpio for possible damage. 

## Purpose 

While connecting different sensors every now and then to Raspberry Pi, there is a high chance that your pins might get damaged. Now, in order to check if your pins are damaged or not, you can use a switch or connect a simple LED and write a code that turns on/off the LED everytime the switch is pressed. However, a simpler method exists that I came across while working with GPIO during this project. This method deploys the usage of a simple gpiotest.sh script which can be run using pigpiod daemon.

The procedure to perform the same is listed below:

## Steps to detect damaged GPIO pin:

1) Go to buildroot directory and run `make menuconfig`.
2) Go to `Target Packages -> Hardware handling -> pigpio`

3) Run the build and load the image in your target hardware.
4) By default, your pigpio daemon shall start running on boot in your hardware. You can confirm the same using the following command:
```bash
ps aux | grep pigpiod
```

This should show the pid of your pigpio daemon as shown in the below screenshot:

![Extra Credit - pigpiod using ps aux](https://user-images.githubusercontent.com/89857796/164799366-80483434-fc50-42ed-9b74-4ae6c9bd0cca.jpg)

If it's not running, don't worry about it. You can run the daemon by simply running pigpiod in your terminal.

![Extra Credit - running pigpiod](https://user-images.githubusercontent.com/89857796/164799617-0f9181eb-9a7c-4776-880f-7765c25c3437.jpg)

5) Run this [script](https://github.com/cu-ecen-aeld/darshitagrawal_hwsingh27_shared/blob/master/gpio/gpiotest.sh) to check which gpio pins are damaged and which are working. You can see the output after running this script as shown below: 

![pigpio test](https://user-images.githubusercontent.com/89857796/164800151-e62569a8-119e-4fef-bc6d-49afe42cf51c.jpg)

6) (Optional) You can kill this daemon anytime by running the following command:
```bash
kill -9 <pid>
```

**Note:** For the duration of the test nothing must be connected to the GPIO (no LEDs, wires, ribbon cables etc.).

### References:
1) https://abyz.me.uk/rpi/pigpio/pigs.html
2) https://github.com/joan2937/pigpio/blob/master/EXAMPLES/Shell/GPIOTEST/gpiotest
3) Check out this [video](https://www.youtube.com/watch?v=sCJFLKWaxHo) understanding the working of this test.
