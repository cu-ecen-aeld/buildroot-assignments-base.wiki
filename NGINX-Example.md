# Overview

This page describes how to set up the **NGINX server** on Buildroot for Raspberry Pi. A working example for Raspberry Pi can be found at this ---- pull request

# Introduction

nginx [engine x] is an HTTP and reverse proxy server, a mail proxy server, and a generic TCP/UDP proxy server, originally written by Igor Sysoev. Wordpress.com and Netflix are the success stories based on nginx.
Reference - https://nginx.org/en/

All the documentation related to the nginx server can be found at - https://nginx.org/en/docs/

# Implementation Steps:

1. This example shows working nginx server configure for Raspberry Pi using Buildroot.
2. For setting up nginx server follow the steps mentioned below, in the Buildroot base repository:

        A. open buildroot directory.

        B. open menuconfig using "$ make menuconfig"

        C. Go to "> Target packages > Networking applications" and press 'y' on 'nginx --->' to select. Then press 'Enter' 
           key.

        D. There are some packages which are selected by default. If you want to add more feature support to your server 
           you can select more modules from the list which is displayed. For example, the 'ngx_http_ssl_module' is not 
           selected by default. If the user wants 'HTTPS' functionality, then this module should be selected. (For this 
           example, all the modules giving extra features are selected)

        E. Once all the necessary modules are selected, 'Save' and 'Exit' from the 'menuconfig'

        F. 
 
        G. 

3. After setting up the Python with Mqtt-paho library, create a rootfs-overlay folder in base_external directory of your Buildroot assignment base and follow steps A and B mentioned above.

4. In menuconfig Go to "> System configuration" and add path of your rootfs_overlay to the users table as mentioned below:

![rootfs_overlay](https://github.com/cu-ecen-5013/final-project-Sankalppund/blob/master/AESD%20Project%20Images/overlay%20path.JPG)

5. Add [Server Client scripts](https://github.com/cu-ecen-5013/buildroot-assignments-base/tree/9648e6530170935479d6e8cd86a845a177529c0f/base_external/rootfs_overlay/bin/MQTT) inside bin directory(create one if you havn't) in rootfs_overlay.

6. run build.sh and load the sdcard.img into sdcard and load this image into your raspberry-pi board.

7. After login, open bin directory where Server Client scripts are stored already.

![Client-Server Scripts](https://github.com/cu-ecen-5013/final-project-Sankalppund/blob/master/AESD%20Project%20Images/Capture1.JPG)

8. On the client-side, run Client-Publisher.py script on the command line to set up MQTT Client and provide IP address of the server you wish to connect with. for example:

           # python2.7 Client-Publisher.py 10.0.0.185

9. On the Server-side, run Server-Subscriber.py script on the command line as below.

           # python2.7 Server-Subscriber.py

![Run Scripts](https://github.com/cu-ecen-5013/final-project-Sankalppund/blob/master/AESD%20Project%20Images/Capture2.JPG)

10. Once the connection is established between client and server, the server will show **connection established with code 0**, and the client will ask for the data you want to send to the server-side.


11. In this way, you can establish communication between client and server using python paho-mqtt and same can be modified as per your application. The working demo is given below In demo section.

12.  [WiFi Setup on Buildroot](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/Wifi-Configuration).


# Demo

The Connection between Client and Server is established and data from client-side has been sent to server-side.

![](https://github.com/cu-ecen-5013/final-project-Sankalppund/blob/master/AESD%20Project%20Images/Capture3.JPG)





 