# Overview
The goal of this lab was to create a small enterprise network that will be continuously built upon.
# Useful Commands & Instructions
Most of the setup commands are covered in previous labs, however, I've provided some helpful techniques below that may be helpful in the future that didn't need to be used, but were provided:
## Saving a Cisco Configuration (They don't save automatically and will be lost on reboot otherwise)
```cisco
copy running-configuration startup-configuration
```
Or, if you want the abbreviated command, use:
```cisco
copy run start
```
## Cisco Configuration Tips
To show the entire configuration use:
```cisco
show run
```
If you're in the `config` mode already, add a `do` in front of the command (`do show run`).
To delete a configuration setting/line:
```cisco
no [CONFIG_LINE_OR_SETTING]
```
## Booting off of a USB (Kali Linux)
1. Obtain a trusted thumb drive
2. Plug the USB into the device (Blue port only..?)
3. Reboot the device and repeatedly press the "F10" key while booting
4. Select "Vendor Product Code... " UEFI (Should be partition 2)
5. Select Kali
6. Select Live Kali AMD64
## Resetting a switch if it has a configuration/password
1. Hold the "Mode" button and plug in the switch (power it on, there's no power button)
2. After ~15 seconds, there should be a message resembling the following:  
 
"The system has been interrupted prior to initializing the
flash filesystem.  The following commands will initialize
the flash filesystem, and finish loading the operating
system software:
flash_init
load_helper
boot
switch:"

This means that the device has been booted into recovery mode. 
3. You'll need to mount "Flash" to edit the configuration: 
Type:
```cisco
flash_init
```
This will mount/initialize the flash file system.
4. Now you should be able to run the following:
```cisco
dir flash:
```
Which will show you the contents of flash.
5. Now delete the configuration and VLAN database:
```cisco
del flash:config.text
```
```cisco
del flash:vlan.dat
``` 
Type:
```cisco
boot
```
And then type `N` to enter setup. 

A note from the professor: "NOTE: on Catalyst Switches, these are synched with the configuration files in NVRAM - deleting them here will cause the switch to boot without a startup-config--it will boot to the factory-fresh default config"
# Issues and Troubleshooting

# Questions/Reflection