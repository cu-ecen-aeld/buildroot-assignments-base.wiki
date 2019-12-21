**(The following changes should be made based on the raspberrypi3_defconfig)**
# Built-in Bluetooth Module setup
## Settings in menuconfig:
Enable Wchar support  
```
Prompt: Enable WCHAR support                                                
Location:                                                              
-> Toolchain  
```
This change should be done first before you can continue to make changes shown below.  
After making this change, you may want to run the clean.sh and do a clean build in order to create the new toolchain.  
  
Include bluez5-util 
```
Prompt: bluez-utils 5.x                                                
Location:                                                             
-> Target packages                                              
-> Networking applications 
```
Include bluez-tools
```
Prompt:bluez-tools 
Location:   
-> Target packages                                              
-> Networking applications 
```
Include the deprecated tools
```
Prompt: build CLI client 
Location:                                             
-> Target packages                                                
-> Networking applications                                     
-> bluez-utils 5.x
```
install tool: hciattach, gatttool,hciconfig, etc
```
Prompt: install deprecated tool
Location:                                             
-> Target packages                                                
-> Networking applications                                     
-> bluez-utils 5.x
-> build CLI client
```
Include the RPI BT fireware
```
Prompt: rpi-bt-firmware 
Location: 
-> Target packages 
-> Hardware handling 
-> Firmware  
```
## Redirect Buildroot to the customized post-image script
Type in the relative directory of the post-image script to your buildroot root directory  
Or you can just put the script under the base_exteranl folder and type in the directory as `../base_external/post-image.sh`
```
Prompt: Custom scripts to run after creating filesystem images
Location:   
-> System configuration 
```
Input the arguments you want for the post-image script as `--add-pi3-miniuart-bt-overlay --add-miniuart`  
If you want to also include SPI and I2C, you can append `--add-SPI-I2C` to the arguments
```
Prompt: Extra arguments passed to custom scripts     
Location: 
-> System configuration 
-> Custom scripts to run after creating filesystem images
```
## Initialization script
Set the root file system overlay as `../rootfs_overlay`
## Verification
After bootup, the command `bt-adapter -l` should list available BT controllers as shown below.
```
Available adapters:
BlueZ 5.50 (<MAC address>)
```
[Pull request for the BT setup](https://github.com/cu-ecen-5013/buildroot-assignments-base/pull/5)
# GATT server on PI
## Settings in menuconfig:  
Include Python
```
Prompt: python3
Location: 
-> Target packages
-> Interpreter languages and scripting    
```
Include dbus_python
```
Prompt: dbus-python
Location:
-> Target packages
-> Hardware handling 
```
Include python_gobject
```
Prompt: python-gobject 
Location: 
-> Target packages
-> Interpreter languages and scripting 
-> External python modules    
```
## Verification
run `./GATT_Advertise` on pi  
run `controller_client` on Windows  
You may need to try client several times before it detects the PI board and receives notifications.
    
[Pull request for GATT server/client](https://github.com/cu-ecen-5013/buildroot-assignments-base/pull/10)