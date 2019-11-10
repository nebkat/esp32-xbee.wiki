# Windows
### Step 1: Download Flashing Tool
Download "Flash Download Tools (ESP8266 & ESP32)" from [Espressif](https://www.espressif.com/en/support/download/other-tools), extract and run.

Select ESP32 DownloadTool:

![Flash tool menu](https://i.imgur.com/40odHkA.png)

### Step 2: Download Latest Firmware
Go to the [latest stable firmware release](https://github.com/nebkat/esp32-xbee/releases/latest) and download:
* `bootloader.bin`
* `partition-table.bin`
* `esp32-xbee.bin`
* `www.bin`

### Step 3: Connect ESP32 XBee
Plug the ESP32 XBee into any XBee programming device, e.g. [XBee Explorer](https://www.sparkfun.com/products/11812) or [SimpleRTK2B](https://www.ardusimple.com/simplertk2b/).

Hold the BOOT button on the ESP32 XBee:

![BOOT button location](https://i.imgur.com/TgarcLD.png)

Then press and release the RESET button on the XBee programming device:

![RESET button location XBee Explorer](https://i.imgur.com/CQlcFdH.png)
![RESET button location SimpleRTK2B](https://i.imgur.com/6fPsxne.png)

If the LED on the ESP32 is no longer flashing, it is now ready for firmware download.

_Be careful: If you hold the BOOT button for 5 seconds without pressing the RESET button, the ESP32 will reset all settings to their default values._

### Step 4: Load Firmware
In the flashing tool, click on the 3 dots beside the empty input boxes and load the previously downloaded files exactly as shown below.

![Flashing configuration](https://i.imgur.com/59q2pm5.png)

_It is important that the offsets exactly match the files:_
* `bootloader.bin` @ `0x1000`
* `partition-table.bin` @ `0x8000`
* `esp32-xbee.bin` @ `0x10000`
* `www.bin` @ `0x210000`

_All other options should be exactly as above, except for the COM port and exact file paths which will be different on your PC._

### Step 5: Flash Firmware
Press the START button and wait for flashing to complete.

![Flashing complete](https://i.imgur.com/N3O6FV2.jpg)

### Step 6: Restart ESP32 XBee
Press the XBee RESET button and the ESP32 will restart with the latest firmware installed.