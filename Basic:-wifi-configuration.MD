**Previous:** [Basic configuration](https://github.com/plan-d-io/P1-dongle/wiki/Basic:-configuration)  

This menu allows you to connect the dongle to your home wifi network.

## Wifi configuration
![](images/wificonfig.PNG)

#### SSID
The dongle automatically scans for wifi networks and shows the detected networks in this list. Select your home wifi network from the list. 
#### Password
The password of your home wifi network.

## Saving the configuration
Save the configuration by clicking on the green `Submit query` button. A green info message indicating the settings have been saved should appear. Settings are applied after a reboot, which you can trigger with the `Restart` button from the Main menu.

## Accessing the dongle once connected to your home network
Please note settings are only applied after a reboot. However it is first recommended to configure the cloud settings before rebooting. After saving the wifi settings and rebooting, the dongle will exit access point mode and connect to your wifi network instead. If the cloud settings are not configured and your network does not support mDNS, you will need to find the P1 dongles' IP address in the client table of your network router in order to access the web interface again.

Please make a note of the wifi networks' name. If your local network supports mDNS, you can use this to access the web interface after connecting the P1 dongle to the network. E.g. if the wifi network is called `COFY33DC`, you will find the web interface at `http://cofy33dc.local`.  

## Troubleshooting
If the LED on the dongle turns blue, this means it has successfully connected to your home wifi network. If a connection did not succeed, the dongle will fall back to access point mode, and the LED will turn green. When connecting to the access point and opening the dongles main portal page, the reason for not being able to connect to the wifi network will be displayed on top (e.g. mistyped the password).

**Next:** [Cloud configuration](https://github.com/plan-d-io/P1-dongle/wiki/Basic:-cloud-configuration)