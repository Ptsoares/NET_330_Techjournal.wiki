# Overview
The goal of this lab is to set up IPSec and use a site-to-site VPN tunnel.
# Useful Commands and Instructions
Network Map (Reference):
![image](https://user-images.githubusercontent.com/71037439/232959322-e748632f-93cd-4e22-adc1-53e989dccecf.png)

## General Configuration
* Add default gateways, IPs, and the necessary default routes for each of the systems.
* Double-check that the interfaces are turned on.
* Check that IPs are assigned to the proper interfaces.
## Champlain Router
![image](https://user-images.githubusercontent.com/71037439/232958698-22e3b610-2959-493b-9d59-389b49b62417.png)

## Middlebury Router
![image](https://user-images.githubusercontent.com/71037439/232959262-da72f7fd-d1b6-4d32-b208-6e888dfdad8a.png)


# Issues and Troubleshooting
My main troubleshooting issue with this lab was that I had forgotten to add the default gateways to both of the servers--this was preventing the servers from sending their packets beyond the switch.
# Questions/Reflection
N/A