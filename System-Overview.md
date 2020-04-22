This page is meant to provide an overview of Power over Ethernet and the goals of the project as it stands at the time of writing. Many of the pieces discussed here will be discussed at length in separate pages, but this should be a good starting point for anyone completely new to the IPRO, regardless of any technical background. 

# Power over Ethernet
A typical Ethernet cable connects a device, such as a laptop or desktop computer, to a network. If this network is connected to the Internet, then the device can also connect to the Internet through it. Power over Ethernet is a technology that enables regular Ethernet cables to power devices in addition to simply connecting them to the network. The technology takes advantage of wires within standard Ethernet cables to do this, meaning that PoE can usually be added on to an existing network of almost any age. 

The main use-case for Power over Ethernet is to power any Internet-capable device with a cable it already needs. This removes the need for additional expensive electrical-installations, as Ethernet cable-runs can be performed by anyone, not just electricians. This means that devices without any real need to connect to the Internet can also be powered via PoE as a cost-saving measure. Examples of devices that are a great match for PoE include Security Cameras, VoIP phones, or even Wi-Fi access points themselves.

# The Project
As it stands, the goal of the project is to create a Power over Ethernet-based lighting system for emergency situations. The system will utilize the affordability and ease-of-use of PoE to control the lights in a building to guide occupants to safety during an emergency. The lights will strobe in the direction of safety. The system will detect dangerous areas, such as those on fire, dynamically and find the best route for the occupants.

The main target deliverable of the project is to create an overhead building prototype that has such a lighting system installed. The lighting system will use many of the same devices that would be appropriate in a full-building installation in order to serve as a proof-of-concept for the idea as a whole. Thus, the building prototype will include several buttons, i.e. 'smoke detectors', that will simulate a room or area being on fire. This information will then be used by the path-finding component of the system to control the model's lights to guide the occupants to safety. 




