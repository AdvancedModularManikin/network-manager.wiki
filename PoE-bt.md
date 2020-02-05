# Advanced Modular Manikin Network Manager Power over Ethernet
The Advanced Modular Manikin Network Manager (AMM Network Manager) is an [IEEE 802.3bt](https://standards.ieee.org/standard/802_3bt-2018.html) compliant Power over Ethernet (PoE) Power Supply Equipment (PSE). IEEE 802.3bt PSE devices are known as Type 3 and Type 4 PSE devices. In order to support the broadest array of modules, the AMM Network Manager is also backwards compatible with earlier 802.3af (Type 1) and 802.3at (Type 2) devices. 

Due to a lack of standardization in the marketplace, different vendors have varying implementations of the 802.3af and 802.3at specifications. The IEEE 802.3bt standard has been deliberately engineered in order to be backwards compatible with the older standards and implementations of PoE. 

Critically - Type 1 (802.3af) and Type 2 (803.at) devices are often not compatible with other devices (even of the same type) due to inconsistencies in vendor implementation. Furthermore, Type 1 (802.3af) and Type 2 (803.at) devices are not forward compatible with IEEE 802.3bt (Type 3 and Type 4) devices

# Power Over Ethernet Types & Compatibility

The AMM Network Manager is compatible with all of the following PoE Powered Devices (PD). 

![PoE Comparison](https://raw.githubusercontent.com/AdvancedModularManikin/network-manager/master/PoE%20Comparison.png) _Source : https://community.fs.com/blog/poe-switch-types.html_

The AMM Network Manager is a fully compliant Type 4 PSE and thus it supports maximum power delivery of up to 100W per port. This high power capability allows module creators maximum flexibility due to the substantial power budget available. This power is especially important for pumps, motors, advanced sensors, and other modules with integrated robotics or animatronics. The AMM Network Manager is also compatible with all other types (Type 1 , Type 2, and Type 3) of devices.

Any implementation of the Network Manager shall be an 802.3bt Type 4 compliant system in order to guarantee compatibility and inter-operation with the broadest array of plug in modules from the largest variety of vendors. This feature is crucial to the versatility and adaptability of the AMM Standard. 

# Higher Power Modules
## AMM Developers Kit & AMM Fluidics Manager
Critically, the AMM Network Manager must be an IEE 802.3bt Type 3 or Type 4 PSE in order to supply enough power to either AMM Fluidics System and/or the AMM Developers Kit (AMMDK). Use of a the AMM Fludics System, AMMDK, or any other high power modules will result in power supply failure at best and in many cases overheating and physical danger to the hardware and the user.

