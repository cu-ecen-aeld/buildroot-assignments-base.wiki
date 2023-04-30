# NGINX

This page describes how to set up the **NGINX server** on Buildroot for Raspberry Pi. A working example for Raspberry Pi can be found at this [Pull Request](https://github.com/cu-ecen-5013/buildroot-assignments-base/pull/17)

## Introduction

nginx [engine x] is an HTTP and reverse proxy server, a mail proxy server, and a generic TCP/UDP proxy server, originally written by Igor Sysoev. Wordpress.com and Netflix are the success stories based on nginx.
Reference - https://nginx.org/en/

All the documentation related to the nginx server can be found at - https://nginx.org/en/docs/

## Implementation Steps:

1. This example shows working nginx server configure for Raspberry Pi using Buildroot.
2. For setting up nginx server follow the steps mentioned below, in the Buildroot base repository:

        A. open buildroot directory.

        B. open menuconfig using "$ make menuconfig"

        C. Go to "> Target packages > Networking applications" and press 'y' on 'nginx --->' to select. Then press 'Enter' 
           key.

        D. There are some packages which are selected by default. If you want to add more feature support to your server 
           you can select more modules from the list which is displayed. For example, the 'ngx_http_ssl_module' is 
           selected if the user wants 'HTTPS' functionality, then this module should be selected. (Packages 
           shown below are the packages selected for this example:)
![](https://github.com/cu-ecen-5013/final-project-SaketPenurkar/blob/master/Images/m1.PNG) 
 
![](https://github.com/cu-ecen-5013/final-project-SaketPenurkar/blob/master/Images/m2.PNG)  

![](https://github.com/cu-ecen-5013/final-project-SaketPenurkar/blob/master/Images/m3.PNG)     
           
        E. Once all the necessary modules are selected, 'Save' and 'Exit' from the 'menuconfig'. Now the 'nginx' server is 
           set up.

3. When the 'nginx' server is set up successfully, a startup script for the server is generated in /etc/init.d named as 'S50nginx'

4. The rootfs_overlay folder has the sample template for html web page at /rootfs_overlay/usr/html/. This web page is displayed the server is accessed.

5. In menuconfig Go to "> System configuration" and add path of your rootfs_overlay to the users table as mentioned below:

![rootfs_overlay](https://github.com/cu-ecen-5013/final-project-Sankalppund/blob/master/AESD%20Project%20Images/overlay%20path.JPG)

6. run build.sh and load the sdcard.img into sdcard and load this image into your raspberry-pi board.

7. Connect your Raspberry Pi to your local network. On boot up, the 'eth0' gets an IP address as shown in the image below:

![](https://github.com/cu-ecen-5013/final-project-SaketPenurkar/blob/master/Images/Bootup.jpg) 

The image shows the IP address assigned to Raspberry pi as 10.0.0.13.

## References Used/Leverage code:
[Reference used](https://github.com/haxxorsid/remote-temp-humidity-rpi)

## Demo 

 Access this address from your local network and the Web page is displayed as shown below:

![](https://github.com/cu-ecen-5013/final-project-SaketPenurkar/blob/master/Images/Extra%20credit%20server.PNG)

In this way, the nginx server is set up using Buildroot on Raspberry Pi.

# Apache

## Creating a local web server using Apache
We can host a web server by installing and running a server application inside Buildroot. NGINX
and Apache are two such open-source server applications. I have used Apache to create the
local server. Below are the steps followed:



 