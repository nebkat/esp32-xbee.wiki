Crashes are indicated by a fast blinking red LED after the ESP32 is restarted. If you are experiencing crashes, you can attempt to resolve them is with a [Full Reset](https://github.com/nebkat/esp32-xbee/wiki/Getting-Started#full-reset), and always make sure you are running the [Latest Firmware](https://github.com/nebkat/esp32-xbee/wiki/Firmware-Update) which should have previously discovered problems fixed.

If you have tried both of these steps and are still experiencing problems, you may have found a new bug in the firmware. The best way to get these fixed is to report them on the [Issues](https://github.com/nebkat/esp32-xbee/issues) page.

Please include:
* Your firmware version e.g. v0.4.2
* The steps to reproduce the crash e.g. set up NTRIP caster without password, connect to WiFi network, etc
* [_If possible_] A core dump, which you can download by accessing http://192.168.4.1/core_dump on the ESP32's hotspot, or with http://{esp32-ip}/core_dump on your home network. _This will still be accessible after you perform a Full Reset, which might be necessary if the crash is being caused by your current configuration._
* [_If possible_] A log from the device, accessible at http://192.168.4.1/log.html, or http://{esp32-ip}/log.html on your home network.

This will allow us to quickly identify the cause of the problem, and we should be able to provide a fix within a few days.