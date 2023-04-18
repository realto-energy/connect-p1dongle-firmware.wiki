If the P1 dongle is not behaving like it should be, you can either _reboot_ or _reset_ it.

## Reboot
Rebooting the device restarts it while keeps configuration settings stored. There are multiple ways to reboot the P1 dongle:
- Through the web interface  
    You can trigger a reboot from the main web page by clicking on the `Restart`button. This is the preferred way to reboot as it keeps the daily consumption and injection values in memory.
- Through Home Assistant  
    If Home Assistant autodiscovery is enabled, there is a 'Utility meter debug' entity under the MQTT devices. By clicking on the `Reboot` switch, a reboot like above is triggered .
- Through MQTT  
    If MQTT is enabled, sending the message `{"value": "true"}` to topic `set/devices/utility_meter/reboot` will trigger a reboot like above.
- With the reset button on the dongle  
    There is a small button on the side of the P1 dongle. Pressing it will trigger a reboot of the device. Actual measurement values will be lost, but settings remain stored.  
- Power cycling
    By disconnecting the dongle from its power source (the P1 port) and then reconnecting it, the device will be restarted like above.

## Reset
Reset the P1 dongle by pressing the LED button for at least 4 seconds. When releasing the button, the P1 dongle will reboot.

Resetting the P1 dongle erases the wifi and cloud settings. After a reset, the P1 dongle will enter access point mode, so you can configure it again.