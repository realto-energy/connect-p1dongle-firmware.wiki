Instructions on how to setup the Arduino IDE to edit and compile the firmware on your own.

### Prerequisites
_This guide is aimed towards Windows users, but the instructions are general enough to be useful for users of other OS'es as well._
* Arduino IDE 1.8.19
* arduino-esp32 core 2.0.8
* Modified [WiFiClientSecure library](https://github.com/realto-energy/connect-p1dongle-firmware/tree/main/WiFiClientSecure)
> The default WiFiClientSecure doesn't support TLS certificate bundle streaming from SPIFFS
* GitHub CLI or Desktop
> This guide uses Github CLI

## Get the firmware code
* Install the latest version of [Github CLI](https://github.com/cli/cli/releases/?ref=techielass.com). Click on _Show all assets_ to find the binary for your OS. Be sure to add git to your PATH.
> Windows users, you can also use [git-scm](https://git-scm.com/download/win) (recommended)
* When prompted, select `main` as the name for the main branch. The rest of the installer options may remain default.
* Verify git works by opening a terminal or command prompt and typing the `git version` command
* In the terminal or prompt, navigate to a folder to store the firmware code in
* Execute the command `git clone https://github.com/realto-energy/connect-p1dongle-firmware.git`. You now have a local copy of this repository.
* If you want to update the local repository to the latest version, use `git pull -p` from inside this folder
> This repository has multiple branches. `main` and `develop` are the most active. You might want to switch to `develop` for the latest firmware by using the command `git checkout develop`.
## Setup your the Arduino IDE
* Install [Arduino IDE 1.8.19](https://www.arduino.cc/en/software) (scroll down to _Legacy IDE_)
* Open Arduino, go to _File_>_Preferences_. Add `https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json` to the _Additional Boards Managers URLs_ field. 
* While you are here, also tick the `compilation` and `upload` options for verbose output, set compiler warnings to default and tick `Display line numbers`. Save.
* Go to _Tools_>_Boards_>_Boards Manager_. Search for `esp32`. Install `esp32` by Espressif Systems version **2.0.8**.
* Go to _Sketch_>_Include Library_>_Manage Libraries_. Search for and install the following libraries
  * `M5Atom` by M5Stack version **0.1.0** (and all dependencies)
  * `HttpClient` by Adrian McEwen version **2.2.0**
  * `PubSubClient` by Nick O'Leary version **2.8.0**
  * `ArduinoJSon` by Benoit Blanchon version **6.19.4**
  * `elapsedMillis` by Peter Feerick version **1.0.6**
* Download the following libraries
  * [ESPAsyncWebserver](https://github.com/me-no-dev/ESPAsyncWebServer/archive/master.zip)
  * [AsyncTCP](https://github.com/me-no-dev/AsyncTCP/archive/master.zip)
* In the Arduino IDE, go to _Sketch_>_Include Library_>_Add .zip Library_ and select the libraries you’ve just downloaded
* Install the [ESP32 Filesystem Uploader](https://randomnerdtutorials.com/install-esp32-filesystem-uploader-arduino-ide/)
* Replace the default WiFiClientSecure library with the one included in this repository
  * Find the default library. E.g. in standard Windows installs, this should be somewhere like `C:\Users\**YOURUSERNAME**\AppData\Local\Arduino15\packages\esp32\hardware\esp32\2.0.8\libraries`
  * Overwrite with the WiFiClientSecure folder included in this repository
* Change the ESP32 partition table
> As of ESP32-arduino core 2.07, a coredump partition is reserved to store core crash debug dumps. This modifies the space available to the SPIFFS partition, making it incompatible with firmware developed on previous versions of the ESP core. This edit reverts that change.
  * Find the default `min_spiffs.csv` partition table. E.g. in standard Windows installs, this should be somewhere like `C:\Users\**YOURUSERNAME**\AppData\Local\Arduino15\packages\esp32\hardware\esp32\2.0.8\tools\partitions`
  * Open the `min_spiffs.csv` file
  * Remove the `coredump` line
  * Edit the `spiffs` line so it ends with `0x30000,`. The file should look like this
```
# Name,   Type, SubType, Offset,  Size, Flags
nvs,      data, nvs,     0x9000,  0x5000,
otadata,  data, ota,     0xe000,  0x2000,
app0,     app,  ota_0,   0x10000, 0x1E0000,
app1,     app,  ota_1,   0x1F0000,0x1E0000,
spiffs,   data, spiffs,  0x3D0000,0x30000,
```
## Compiling the firmware
* Restart the Arduino IDE
* Open the `connect-p1dongle-firmware.ino` file in this repository
* Go to _Tools_>_Board_>_ESP32 Arduino_ and select _M5Stack-ATOM_
* Go to _Tools_>_Upload Speed_ and select _115200_
* Go to _Tools_>_Partition Scheme_ and select _Minimal SPIFFS (Large APPS with OTA)_
* Connect the dongle through USB
* Go to _Tools_>_Port_ and select the COM port of your dongle
* Compile and upload the firmware to the dongle
* When upload has finished, go to _Tools_>_ESP32 Sketch Data Upload_
* You can now open a serial monitor to view debug output. Don't forget to set the baud rate of serial monitor to 115200.