**Previous:** [Cloud configuration](https://github.com/plan-d-io/P1-dongle/wiki/Basic:-cloud-configuration)  

This menu allows you to configure the firmware update functionality of the dongle.

## Firmware update
#### Automatically check for firmware updates
If checked, the dongle will check this Github repository every 24 hours to check if new firmware is available. If so, it will display a notice on the dongles main page. 
#### Automatically install firmware updates
If checked, the dongle will automatically install new firmware if detects a new release is available. This update takes around 2-3 minutes, the dongles' LED will appear red and the dongle will reboot several times during this process.

By default, this update check (and the NTP time sync) is the **only** data connection the dongle will ever make to a remote server (unless you have configured remote services under Cloud configuration). The update feature only connects to this repository.

**Next:** [Digital meter configuration](https://github.com/plan-d-io/P1-dongle/wiki/Basic:-digital-meter-configuration)