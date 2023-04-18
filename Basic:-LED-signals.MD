The P1 dongle has a built-in LED, which also functions as a button (see: resetting the dongle). The LED allows basic user feedback depending on its colour and behaviour.

|**Colour**|**State**|**Info**|
|---|---|---|
|Red|Steady|Dongle is booting or updating|
|Green|Steady|Dongle is in access point mode and connected to the digital meter|
|Green|Flashing|Dongle is in access point mode, but no digital meter was detected*|
|Blue|Steady|Dongle is connected to the wifi network without errors|
|Blue|Flashing|Dongle is connected to the wifi network with one or multiple errors|

Possible errors when connected to the wifi network are:
- Digital meter not detected or not supported
- Could not connect to the configured MQTT broker or cloud service

When accessing the main portal page of the P1 dongle, the error states are displayed on top.

*Did you [activate the P1 port](https://github.com/plan-d-io/P1-dongle/wiki/Basic:-preparing-the-digital-meter)?