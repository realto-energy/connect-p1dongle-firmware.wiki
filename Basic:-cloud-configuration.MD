**Previous:** [Wifi configuration](https://github.com/plan-d-io/P1-dongle/wiki/Basic:-wifi-configuration)  

This menu allows you to setup data integrations with both local and remote (cloud) servers and services. Please make sure you know the configuration details of your Home Assistant installation or local or remote MQTT broker.

![](images/cloudconfig.PNG)

## MQTT configuration
MQTT is a lightweight protocol that transports small messages between devices. The P1 dongle can act as a MQTT client, to both local or remote brokers, using a plaintext or encrypted (TLS) channel. In this section you can configure the MQTT settings. 

The P1 dongle uses the MQTT integration of Home Assistant. If you want to use the P1 dongle together with Home Assistant, make sure the MQTT broker (mosquitto) is running on Home Assistant, and configure the P1 dongle MQTT settings to point to the IP of your Home Assistant.  

>Currently, it's not possible to configure a bespoke topic structure or payload formatting. Please see the *MQTT formatting* page for more information about the default topic structure and payload formatting used. 

#### Use MQTT Client
When checked, the P1 dongle will push every meter data update to the configured MQTT broker.
#### Broker hostname or IP address
Set the hostname, IP address or URL of the MQTT broker. The following entries are allowed
|**Type**|**Example**|**Info**|
|---|---|---|
|IP address|10.42.0.1|Local or remote IP address of broker|
|hostname|homeserver|hostname of broker on **local** network|
|mDNS hostname|homeserver.local|mDNS hostname of broker on **local** network|
|URL|io.adafruit.com|URL of local or remote broker|
>When using a hostname, the P1 dongle will attempt a mDNS resolve to find the IP address of the broker on your local network. Depending on the settings of your router, this may or may not work. If not, use the IP address of your local broker.
#### Broker hostname or IP address
Set the port number of the MQTT broker. Standard values are
|Port|Info|
|---|---|
|1883|Plaintext connections (for use on local network)|
|8883|Encrypted TLS connections|
#### Use TLS (SSL)
When checked, the P1 dongle will use a secure, encrypted channel to the MQTT broker (MQTT over TLS).
>Make sure your broker accepts TLS connections, and that you have set the correct port. Otherwise, the P1 dongle will hang for some time while trying to negotiate the secure channel, and no data will ever be transferred.
>TLS is **strongly** recommended when using a remote broker, but not recommended when using a local broker.
#### Client ID (optional)
The name the P1 dongle will use to identify itself with the MQTT broker. Defaults to the unique P1 dongle ID.
#### Use MQTT auth (optional)
When checked, the P1 dongle will authenticate itself with the MQTT broker.
#### Client username (optional)
Username to be used while authenticating (only used if MQTT auth is checked).
#### Client password (optional)
Password to be used while authenticating (only used if MQTT auth is checked).
#### Use Home Assistant MQTT discovery
When checked, the P1 dongle will perform a Home Assistant MQTT autodiscovery. This will automatically create a *Utility meter* card and associated sensors in the MQTT integration panel of Home Assistant, which you can then add to your dashboard. See the Home Assistant support page for more details.
#### Send debug info (optional)
When checked, the P1 dongle will periodically send debug information to the configured MQTT broker, and create a *Utility meter debug* card in Home Assistant. Useful when you want to troubleshoot the P1 dongle. See the Debug information page for more details.

## EnergieID integration
[EnergieID](https://www.energieid.be/) is a free and open service helping you to organise all your energy data in one place. The P1 dongle has native support for their platform, allowing you to follow up your energy data within the EnergieID website and Android or iOS app. Please see the *EnergieID integration* page for more details.
#### Send metering data to EnergieID
When checked, the P1 dongle will push every meter data update to EnergieID.
#### Webhook URL
The webhook URL of your EnergieID profile. Please see the *EnergieID integration* page for more details.

## General settings
#### Throttle data push (sec)
If set to a value *X* higher than 0, the P1 dongle will only send meter data updates every *X* seconds.
If set to 0, the P1 dongle will push every meter data update as they arrive (default: every second).

## Saving the configuration
Save the configuration by clicking on the green `Submit query` button. A green info message indicating the settings have been saved should appear.

Please note settings are only applied after a reboot. You can trigger a reboot by pressing the `Restart` button on the main page. 

If you have configured the wifi and cloud settings, you should be good to go. The rest of the settings are optional.

**Next:** [Dongle configuration](https://github.com/plan-d-io/P1-dongle/wiki/Basic:-dongle-configuration)