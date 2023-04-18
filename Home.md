The P1 dongle is a open-source software and hardware project allowing anyone to connect the P1 dataport of their digital energy meter to their local network and/or the internet, giving them access to their real-time energy usage data. It is a DIY project, requiring different degrees of technical savviness depending on how you approach it.  

![](images/P1dongles.jpg)

The P1 dongle only forwards data received from the P1 port. The main use case of this project is as a companion device to a local [Home Assistant](https://www.home-assistant.io/) installation or to any service supporting MQTT (local or remote). 

# Build instructions
This section contain the instructions on how to assemble the P1 dongle and load the firmware on it. There are different ways to approach this.  
### Do It Yourself
**[Build instructions:](https://github.com/realto-energy/connect-p1dongle-firmware/wiki/Build:-DIY-instructions)**  
- [Building from scratch](https://github.com/realto-energy/connect-p1dongle-firmware/wiki/Build:-DIY-instructions#building-from-scratch)  
    _The die-hard maker is always looking for ways to repurpose those components they have lying around_  
- [Using the recommended hardware](https://github.com/realto-energy/connect-p1dongle-firmware/wiki/Build:-DIY-instructions#using-the-recommended-hardware)  
_Buy the recommended components and heat up your soldering iron_  
- [Using the DIY assembly kit](https://github.com/realto-energy/connect-p1dongle-firmware/wiki/Build:-DIY-instructions#using-the-diy-assembly-kit)  
_Same as above, but using a custom PCB_  
- [Manufacturing your own PCBs](https://github.com/realto-energy/connect-p1dongle-firmware/wiki/Build:-DIY-instructions#manufacturing-your-own-custom-pcb)  
_The design files of the P1-dongle are provided open source_  

**[Flashing instructions](https://github.com/realto-energy/connect-p1dongle-firmware/wiki/Build:-flashing-instructions)**

**[Compiling instructions (including how to set up your IDE)](https://github.com/realto-energy/connect-p1dongle-firmware/wiki/Build:-compiling-instructions)**
### Using a pre-assembled unit  
- COMING SOON  
    _Absolutely no soldering or firmware flashing involved. Also: no fun involved_

# Basic installation and usage
How to connect the dongle to the P1 port and get the metering data to the local network or internet. Note that these instructions are mainly targetted towards the [recommended hardware](https://github.com/realto-energy/connect-p1dongle-firmware/wiki/Build:-DIY-instructions#using-the-recommended-hardware).
- [Preparing your digital meter (READ FIRST)](https://github.com/realto-energy/connect-p1dongle-firmware/wiki/Basic:-preparing-the-digital-meter)
- [Connecting the dongle](https://github.com/realto-energy/connect-p1dongle-firmware/wiki/Basic:-connecting-the-P1-dongle)
- [Basic configuration](https://github.com/realto-energy/connect-p1dongle-firmware/wiki/Basic:-configuration)  
    * [Wifi configuration](https://github.com/realto-energy/connect-p1dongle-firmware/wiki/Basic:-wifi-configuration)
    * [Cloud configuration](https://github.com/realto-energy/connect-p1dongle-firmware/wiki/Basic:-cloud-configuration)
    * [(Optional) Dongle configuration](https://github.com/realto-energy/connect-p1dongle-firmware/wiki/Basic:-dongle-configuration)
    * [(Optional) Digital meter configuration](https://github.com/realto-energy/connect-p1dongle-firmware/wiki/Basic:-digital-meter-configuration)
    * [(Optional) External IO](https://github.com/realto-energy/connect-p1dongle-firmware/wiki/Basic:-external-io-configuration)
- [LED signals](https://github.com/realto-energy/connect-p1dongle-firmware/wiki/Basic:-LED-signals)
- [Rebooting/resetting the P1 dongle](https://github.com/realto-energy/connect-p1dongle-firmware/wiki/Basic:-resetting-the-P1-dongle)
# Advanced
Topics not covered above
- [Using the P1 dongle together with another dongle](https://github.com/realto-energy/connect-p1dongle-firmware/wiki/Advanced:-multiple-dongles)
- Home Assistant integration
- [MQTT format](https://github.com/realto-energy/connect-p1dongle-firmware/wiki/Advanced:-MQTT-format)