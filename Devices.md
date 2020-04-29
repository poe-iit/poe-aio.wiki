# Network Infrastructure Devices
These devices are the prerequisite devices to enable the PoE system. They create a network so that the [Network Client Devices](#Network-Client-Devices) can communicate with each other to manage the [Hardware Devices](#Hardware-Devices).
## Cisco Switch
<img align="left" src="https://github.com/poe-iit/POE-wiki/blob/master/CiscoPOESwitchCatalystDigitalBuilding.jpg" width="30%" height="30%">

This device serves as a PoE injector, supplying any attached PoE capable devices with both power and data connection. Note that this is a switch, not a router: the switch does not deal in the realm of "IP addresses," meaning if the connected devices need to be connected to the internet, a router must be used (i.e. the Asus Router below). 

## Asus Router
This is a typical consumer wireless router, which is connected to the internet via a wired Ethernet cable. Next, one of its ports is connected to the Cisco switch in order to let every device that the switch is connected to have access to the internet. 

The router is wireless, so personal computers can be connected to the same network as PoE devices without a wired connection. This is useful for using SSH to configure any of the various Raspberry Pis found in the system. 

# Network Client Devices
These devices are supplied with PoE power and interfaced with the network in order to communicate with each other. They control the lighting system either directly, or through one of the Hardware Devices. They communicate with the [Hardware Devices](#Hardware-Devices) and each other via the network created by the [Network Infrastructure Devices](#Network-Infrastructure-Devices).

**Note**: None of these devices inherently support PoE - one of the Interface Devices must be used to take a PoE injected ethernet cable and produce separate power (in various form factors) and (normal) Ethernet.

## Hardware Control Pi
This Raspberry Pi is in charge of accepting HTTP messages from the Web-Interface and Button clients and translating them into appropriate control signals to control the lights. The device is physically located on the ceiling of the original prototype. 

The Raspberry Pi is connected to a 5-volt relay, which itself is connected to the Hubbel PowerHUBB control device. The 5-volt relay will excite outputs based on the input from the Raspberry Pi, and these outputs will signal to the Hubbel Powerhub what lights to be turned on, according to the rules setup in the PowerHUBB's software See [Hubbel PowerHUBB ](#Original-Prototype---Hubbel-PowerHUBB) for more information. 

The `golang` code that runs on this device is `client2.go`. This code will start an HTTP server that will listen for requests from client devices. Once a request is recieved, it will extract the `emergencyType` from the recieved POST request. The appropriate GPIO pins (connected to the 5v-relay) will then be set accordingly.

## Web-Interface Pi
This Raspberry Pi is one of the two existing control devices that send HTTP requests to the [Hardware Control Pi](#Hardware-Control-Pi) in order to control the lighting system via the network. Its user-interface is a simple Webapp.

This Pi has a touchscreen display attached and is enclosed inside a 3D-printed case. The user can signal lighting for different emergencies based on what the user presses on the web-interface. 

The `golang` code that runs on this device is `server.go`. This code will start both the Webapp frontend, which presents the user with 4 emergency types. Once the user chooses a type, the frontend will communicate the message selected to the backend HTTP server, which will then send the received emergency type to the [Hardware Control Pi](#Hardware-Control-Pi), where it takes over.

## Button Pi

This Raspberry Pi is one of the two existing control devices that send HTTP requests to the [Hardware Control Pi](##Hardware-Control-Pi) in order to control the lighting system via the network. Its user-interface is one or more physical buttons. It is also the only Raspberry Pi Zero currently being used. 

The `golang` code that runs on this device is `client1.go`. The code will monitor the input GPIO pins that are connected physical buttons. Once one of these buttons is pressed, it will then send the received emergency type to the [Hardware Control Pi](##Hardware-Control-Pi), where it takes over.

# Hardware Devices
These devices are in charge of physically powering or controlling the lighting system. They are controlled either directly by the [Network Client Devices](#Network-Client-Devices), or by proxy through another Hardware Device. 

Devices marked with 'Original Prototype' are only present in the original prototype and are not planned to be included in the new prototype.

## Original Prototype - Hubbel PowerHUBB
This device is controlled via various control pins. These control pins can trigger software defined rules that can be setup to turn on/off one or more lights. The rules can vary physical parameters like brightness, or initiate lighting patterns (strobing etc.). 

The PowerHUBB physically powers lights and is itself powered through PoE (check?). It is the foundation for the original prototype, where it was used to trigger appropriate LED strips of different color according to an Emergency Type. It is being considered for replacement due to its inability to provide the control signals for the RGB LED strip(s) in the second prototype. 

TODO: More information here if it doesn't get replaced.
## RGB LED Strips
<img align="left" src="https://github.com/poe-iit/POE-wiki/blob/master/LEDStrips.jpg" alt="alt text" width="30%" height="30%">

This 16.4ft of individually addressable 5v RGB LEDs is to be used to light up the second prototype to showcase the emergency lighting system. 

The LEDs are individually addressable to provide the level of control required to lead occupants away from danger. They are addressed through one shared control line, whose signal timing requirements [should be met by a newer Raspberry Pi](https://learn.adafruit.com/neopixels-on-raspberry-pi) when using the [Adafruit CircuitPython Neopixel library](https://github.com/adafruit/Adafruit_CircuitPython_NeoPixel). However, it is important that the control signals are stepped up to 5v using the [3v to 5v Level Shifter](3v-to-5v-Level-Shifter). 

## 3v to 5v Level Shifter  ##
<img align="left" alt="alt text" src="https://github.com/poe-iit/POE-wiki/blob/master/3vto5v.jpg" width="30%" height="30%">  

To be used to shift the LED control signals produced by the Raspberry Pi from 3v to 5v. This is needed since 5v power lines on the LED strips could disrupt a lower voltage control signal.         



## nbsp; Ethernet/USB Raspberry Pi Expansion Board  ##
<img align="left" alt="alt text" src="https://github.com/poe-iit/POE-wiki/blob/master/ExpansionBoard.jpg" width="30%" height="30%">

To be used to retrofit the Raspberry Pi Zero (the [Button Pi](#Button-Pi))with both a USB and Ethernet input without overly adding to its size. 

## Power over Ethernet Splitters ##
<img align="left" src="https://github.com/poe-iit/POE-wiki/blob/master/SplitterBarrel.jpg" width="30%" height="30%">

These splitters take a PoE injected ethernet cable as an input and provide an Ethernet cable (connected to the associated network) as its first output, and either a 5v MicroUSB or 5v Barrel connector as its second power output. 
<img align="left" src="https://github.com/poe-iit/POE-wiki/blob/master/SplitterMicroUSB.jpg" width="30%" height="30%">

The MicroUSB variety are used for power devices like the Raspberry Pis, while the barrel output is used alongside the DC power jack adapters to provide a power terminal for less sophisticated components.

## DC Power Jack Adapters
<img align="left" src="https://github.com/poe-iit/POE-wiki/blob/master/BarrelJack.jpg" width="30%" height="30%">

These simply take a 5v (or up to 12V) barrel connector input from the Barrel [Power over Ethernet Splitters](#Power-over-Ethernet-Splitters) and provide accessible terminals for powering the LED strips, 3v to 5v Level Shifter, or any other 5v device without a standard power port. 


