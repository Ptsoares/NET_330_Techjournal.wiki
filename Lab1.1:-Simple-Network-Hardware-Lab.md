# Summary
The goal of this lab is to expose users to setting up hardware as opposed to just simulating network management with Packet Tracer. A simple network will be created that resembles the following diagram: 

![image](https://user-images.githubusercontent.com/71037439/213280613-bdb24de2-c0f8-48de-97e5-3ed967e65371.png)

# Useful Commands and Instructions
Under device manager, located the "Ports" section and look for the "serial port" label--there you'll find "COM" followed by a number. Record this for later use. 
 
Launch PuTTY and set the connection type to "serial". In the serial line, enter the COM[NUMBER] value you just located in device manager. Click "serial" in the left sidebar, another menu should populate. Check that the settings reflect the notes (in this case double check the COM number and set flow control to "none", the other default values are good. From here you should be able to select "open" and get access to the switch as long as it's plugged in and the power is on.
reference:[https://www.cisco.com/c/en/us/support/docs/smb/switches/cisco-small-business-300-series-managed-switches/smb4984-access-the-cli-via-putty-using-a-console-connection-on-300-a.html](https://www.cisco.com/c/en/us/support/docs/smb/switches/cisco-small-business-300-series-managed-switches/smb4984-access-the-cli-via-putty-using-a-console-connection-on-300-a.html)

When the router is being access via PuTTY and the boot has finished, say "no" to initial configuration dialogue. confirm "yes" to terminate autoinstall. Select "enter" or "return" to display the router prompt.

Notes reference: Initial config for 1841 router (see manual config on pg. 20): [http://www.ciscomanual.net/cisco-1841/](http://www.ciscomanual.net/cisco-1841/)

Once in the terminal, run:
```
enable
```
which will bring you into the EXEC mode to start configuring, while:
```
show run
```
will provide your current configuration. this should show the IP address and shutdown state, etc.
```
configt
```
will configure from terminal. From here, specify the interface:
```
interface FastEthernet0/0
```
Configure the ip address, use `?` when unsure about providing parameters:
```
ip address 192.168.3.1 255.255.255.0
```
Turn the interface on:
```
no shutdown
```
Once this is in the "up" state, you can then go back to the Kali box and configure the IP to fit within the subnet, and make sure to specify the default gateway as the IP you just used while setting up the router.

Repeat this process with the other system / FastEthernet0/1 port.
# Troubleshooting
* "?" is used to identify syntax.
* Make sure to use manual config upon startup (select "no" when prompted for automated setup)
# Questions / Prompts
N/A