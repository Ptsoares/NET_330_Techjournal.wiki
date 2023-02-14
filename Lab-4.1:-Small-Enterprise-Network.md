# Overview
The goal of this lab was to create a small enterprise network that will be continuously built upon.
# Useful Commands & Instructions
Most of the setup commands are covered in previous labs, however, I've provided some helpful techniques below that may be helpful in the future that didn't need to be used, but were provided:
## Saving a Cisco Configuration (They don't save automatically and will be lost on reboot otherwise)
```
copy running-configuration startup-configuration
```
Or, if you want the abbreviated command, use:
```
copy run start
```
## Cisco Configuration Tips
To show the entire configuration use:
```
show run
```
If you're in the `config` mode already, add a `do` in front of the command (`do show run`).
To delete a configuration setting/line:
```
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
# Issues and Troubleshooting

# Questions/Reflection