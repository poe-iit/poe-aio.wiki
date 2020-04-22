# Network Infrastructure Devices
These devices are the prerequisite devices to enable the PoE system. 
## Cisco Switch
This device serves as a PoE injector, supplying any attached PoE capable devices with both power and data connection. Note that this is a switch, not a router: the switch does not deal in the realm of "IP addresses," meaning if the connected devices need to be connected to the internet, a router must be used (i.e. the Asus Router below). 

## Asus Router
This is a typical consumer wireless router, which is connected to the internet via a wired ethernet cable. Next, one of its ports is connected to the Cisco switch in order to let every device that the switch is connected to have access to the internet. 

The router is wireless, so personal computers can be connected to the same network as PoE devices without a wired connection. This is useful for using SSH to configure any of the various Raspberry Pis found in the system. 

# Network Client Devices
These devices are those actually being either supplied with PoE power or interfaced with the network in order to communicate with each other, or, for most devices, some combination of both. 

**Note**: None of these devices inherently support PoE - one of the devices found in the interface devices must be used to take a PoE injected ethernet cable and produce separate power (in various form factors) and (normal) Ethernet.
## Hardware Control Pi
This Raspberry Pi is in charge of accepting HTTP messages from the Web-Interface and Button clients and translating them into appropriate control signals to control the lights. This Raspberry Pi is physically located on the ceiling of the original prototype. 

The Raspberry Pi is connected to a 5-volt relay, which itself is connected to the Hubbel PowerHUBB control device. The 5-volt relay will excite outputs based on the input from the Raspberry Pi, and these outputs will signal to the Hubbel Powerhub what lights to be turned on, according to the rules setup in the PowerHUBB's software (see Hubbel PowerHUBB question for more information). [Link-name2](#Asus-Router)

The `golang` code that runs on this device is `client2.go`.
## Web-Interface Pi
## Button Pi
