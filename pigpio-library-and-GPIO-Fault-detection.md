# Overview

pigpio is a C library for the Raspberry Pi which allows control of the GPIO. This page describes how pigpio library can be exploited for various GPIO applications and how we can use it to test Raspberry Pi gpio pins for possible damage. 

## Purpose of GPIO fault test script:

While connecting different sensors every now and then to Raspberry Pi, there is a high chance that your pins might get damaged. Now, in order to check if your pins are damaged or not, you can use a switch or connect a simple LED and write a code that turns on/off the LED everytime the switch is pressed. However, a simpler method exists that I came across while working with GPIO during this project. This method deploys the usage of a simple gpiotest.sh script which can be run using pigpiod daemon.

The procedure to perform the same is listed below:

## Steps to enable pigpio:

1) Go to buildroot directory and run `make menuconfig`.
2) Go to `Target Packages -> Hardware handling -> raspi-gpio`
3) Go to `Target Packages -> Hardware handling -> pigpio`
4) Run the build and load the image in your target hardware.
5) By default, your pigpio daemon shall start running on boot in your hardware. You can confirm the same using the following command:
```bash
ps aux | grep pigpiod
```
This should show the pid of your pigpio daemon as shown in the below screenshot:

![Extra Credit - pigpiod using ps aux](https://user-images.githubusercontent.com/89857796/164799366-80483434-fc50-42ed-9b74-4ae6c9bd0cca.jpg)

If it's not running, don't worry about it. You can run the daemon by simply running pigpiod in your terminal.

![Extra Credit - running pigpiod](https://user-images.githubusercontent.com/89857796/164799617-0f9181eb-9a7c-4776-880f-7765c25c3437.jpg)

## Sample Code

Sample code for DHT11 humidity sensor based on pigpio library can be found [here](https://github.com/cu-ecen-aeld/darshitagrawal_hwsingh27_shared/blob/master/humidity/humidity.c)  

Make sure to add `-lpigpio` as LIBS in your makefile.  
  
## Test for possible GPIO pin damage 

Run this [script](https://github.com/cu-ecen-aeld/darshitagrawal_hwsingh27_shared/blob/master/gpio/gpiotest.sh) to check which gpio pins are damaged and which are working. You can see the output after running this script as shown below: 

![pigpio test](https://user-images.githubusercontent.com/89857796/164800151-e62569a8-119e-4fef-bc6d-49afe42cf51c.jpg)

**Note:** For the duration of the test nothing must be connected to the GPIO (no LEDs, wires, ribbon cables etc.).

## Possible errors encountered while working with pigpio

1) **Error: Can't lock /var/run/pigpio.pid**  

If you encounter an error similar to the below screenshot,

![cant lock error](https://user-images.githubusercontent.com/89857796/165648877-db668cd5-7c5b-492b-9f04-df526daa2498.jpg)

write the following commands on the terminal:

```bash
ps aux | grep pigpiod
kill -9 <pid>
```

2) If you can not find your pid using ps aux | grep pigpiod,  

![Error-2](https://user-images.githubusercontent.com/89857796/165649117-93dbe821-14c7-4f8f-a9b5-cb4483c183b1.jpg)

run the following command from the root directory: 

```bash
cat /var/run/pigpio.pid
kill -9 <pid>
```

3) **Error: Unhandled signal <number>, terminating**  

If you get an error like the below screenshot every time you give signal like SIGINT or SIGTERM to terminate your pigpio-based code, 

![Unhandled signal error](https://user-images.githubusercontent.com/89857796/165650219-a4907f29-e8c2-4b50-8160-df780daf0c87.jpg)

By default, pigpio sets up to handle all signals but you have to attach a function to the signal. You can use ```gpioSetSignalFunc()``` like ```gpioSetSignalFunc(SIGINT, function)``` to handle the signal. You can find more information on this function [here](https://abyz.me.uk/rpi/pigpio/cif.html#gpioSetSignalFunc).

### References:
1) https://abyz.me.uk/rpi/pigpio/pigs.html
2) https://github.com/joan2937/pigpio/blob/master/EXAMPLES/Shell/GPIOTEST/gpiotest
3) Check out this [video](https://www.youtube.com/watch?v=sCJFLKWaxHo) understanding the working of this test.
