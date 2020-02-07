# Router Functionality
The primary purpose of the Network Manager is to provide network access to all connected AMM Modules. The software and configuration used to deliver this functionality is detailed in the [Linux Config](https://github.com/AdvancedModularManikin/network-manager/wiki/Linux-Config) wiki article.

# Power over Ethernet Details
The other crucial functionality the Network Manager provides is powering all connected AMM Segment Modules. Fortunately, modern Power over Ethernet (PoE) standards allow the Network Manager to minimize the size of the AMM Segment Connector by using the ethernet conductors to also deliver hi levels of power to the connected AMM Segment Modules. This enables modules to directly power pumps, animatronics, and other physical actuations without requiring external power. Details of what version of the PoE standard is utilized, and why, are available in [this article](https://github.com/AdvancedModularManikin/network-manager/wiki/Power-over-Ethernet-(PoE)).

# Technology Selection
The [Design Notes](https://github.com/AdvancedModularManikin/network-manager/wiki/Design-Notes) wiki article discusses the selection of PoE and some of the other data and power transmission technologies considered during the development of AMM.