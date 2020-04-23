Overview

This page describes how to set up the MQTT Client-Server model on Buildroot using python libraries. A working example for Raspberry Pi can be found at this "Add pull request"

Introduction

The MQTT protocol is a machine-to-machine (M2M)/”Internet of Things” connectivity protocol. Designed as an extremely lightweight publish/subscribe messaging transport, it is useful for connections with remote locations where a small code footprint is required and/or network bandwidth is at a premium.

Paho is an [Eclipse Foundation](https://www.eclipse.org/paho/) project.

You can learn more about the Python paho-mqtt library here : [Paho Mqtt](https://pypi.org/project/paho-mqtt/)

Implementation Steps:

1. This working example of MQTT Server/Client needs python2.7 or above setup on Buildroot.
2. For setting up python2.7 follow below-mentioned steps in your Buildroot assignment base:

          A. open buildroot directory.

          B. open menuconfig using "$ make menuconfig"

          C. Go to "> Target packages > Interpreter languages and scripting" and select python package.

          D. After selecting the python package go to the "core python module" and select the below-mentioned packages.

 