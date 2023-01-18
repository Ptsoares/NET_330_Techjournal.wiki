# Summary
The goal of this lab is to expose users to setting up hardware as opposed to just simulating network management with Packet Tracer. A simple network will be created that resembles the following diagram: 

![image](https://user-images.githubusercontent.com/71037439/213280613-bdb24de2-c0f8-48de-97e5-3ed967e65371.png)

# Useful Commands and Instructions
Starting point, setting up router with PuTTY (later reference for notes):[https://www.cisco.com/c/en/us/support/docs/smb/switches/cisco-small-business-300-series-managed-switches/smb4984-access-the-cli-via-putty-using-a-console-connection-on-300-a.html](https://www.cisco.com/c/en/us/support/docs/smb/switches/cisco-small-business-300-series-managed-switches/smb4984-access-the-cli-via-putty-using-a-console-connection-on-300-a.html)


Initial config for 1841 router (see manual config on pg. 20): [http://www.ciscomanual.net/cisco-1841/](http://www.ciscomanual.net/cisco-1841/) 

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