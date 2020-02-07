# Advanced Modular Manikin Network Manager Power over Ethernet
The Advanced Modular Manikin Network Manager (AMM Network Manager) is an [IEEE 802.3bt](https://standards.ieee.org/standard/802_3bt-2018.html) compliant Power over Ethernet (PoE) Power Supply Equipment (PSE). IEEE 802.3bt PSE devices are known as Type 3 and Type 4 PSE devices. In order to support the broadest array of modules, the AMM Network Manager is also backwards compatible with earlier 802.3af (Type 1) and 802.3at (Type 2) devices. 

Due to a lack of standardization in the marketplace, Type 1 (802.3af) and Type 2 (803.at) devices are often not compatible with other devices (even of the same type) due to inconsistencies in vendor implementation. Furthermore, Type 1 (802.3af) and Type 2 (803.at) devices are not forward compatible with IEEE 802.3bt (Type 3 and Type 4) devices.

IEEE 802.3bt (and thus the AMM Network Manager) has been deliberately engineered in order to be backwards compatible with all the older standards and implementations of PoE while adding higher power options and more advanced negotiation and monitoring features.

# Power Over Ethernet Types & Compatibility

The AMM Network Manager is compatible with all of the following PoE Powered Devices (PD). 

![PoE Comparison](https://raw.githubusercontent.com/AdvancedModularManikin/network-manager/master/PoE%20Comparison.png) _Source : https://community.fs.com/blog/poe-switch-types.html_

The reference implementation AMM Network Manager described in this repository is a fully compliant Type 4 PSE and thus it supports maximum power delivery of up to 100W per port. This high power capability allows module creators maximum flexibility by providing every module with a  substantial power budget. This high power is especially important for pumps, motors, advanced sensors, and other modules with integrated robotics or animatronics. The AMM Network Manager is also backwards compatible with all other device types (Type 1, Type 2, and Type 3).

The AMM Network Manager shall be an IEE 802.3bt Type 4 compliant system in order to guarantee compatibility and inter-operation with the broadest array of plug in modules from the largest variety of vendors. This feature is crucial to the versatility and adaptability of the AMM Standard. 

Furthermore, the AMM Network Manager makes use of the advanced negotiation and power monitoring functionality afforded by IEEE 802.3bt hardware to enable safe, reliable, and fault tolerant operation of the AMM system. 

Each module utilizes the PoE standard to make a request for it's individual power allocation. The AMM Network Manager then calculates the total power budget of the system and utilizes the PoE standard to grant or deny various modules their power allocations. Furthermore, the AMM Network Manager utilizes the IEEE 802.3bt hardware to continuously monitor the power consumed by each and every module. The AMM Network Manager is able to issue warnings and if necessary cut off power to any malfunctioning modules in order to protect the hardware and the user from fault conditions.

# Higher Power Modules
## AMM Developers Kit & AMM Fluid Manager
The reference implementation of the [AMM Fluid System](https://github.com/AdvancedModularManikin/fluid-manager), developed using the [AMMDK](https://github.com/AdvancedModularManikin/development-kit), utilizes IEEE 802.3bt to draw sufficient power to drive a pneumatic pump used to pressurize the system. With previous versions of the PoE standard, this would not be possible.

Use of the AMMDK, or any other AMMDK-derived modules, such as the AMM Fluid Manager, with non IEEE 802.3bt PSE devices will result in faulty operation caused by power supply failure and power supply sequencing issues. Using a high powered module with a non IEEE 802.3bt PSE also poses physical danger to the hardware and the user due to faults resulting from overcurrent and overheating.
