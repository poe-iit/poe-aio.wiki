# Infrastructure Devices
These devices are the prerequisite devices to enable the PoE system. 
## Cisco Switch
This device serves as a PoE injector, supplying any attached PoE capable devices with both power and data connection. Note that this is a switch, not a router: the switch does not deal in the realm of "IP addresses," meaning if the connected devices need to be connected to the internet, a router must be used (i.e. the Asus Router below). 

## Asus Router
This is a typical consumer wireless router, which is connected to the internet via a wired ethernet cable. Next, one of its ports is connected to the Cisco switch in order to let every device that the switch is connected to have access to the internet. 

The router is wireless, so personal computers can be connected to the same network as PoE devices without a wired connection. This is useful for using SSH to configure any of the various Raspberry Pis found in the system. 

# Client Devices
