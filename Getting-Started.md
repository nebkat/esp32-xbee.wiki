This guide describes how to connect to and configure the ESP32 XBee.

If you've just received your ESP32 XBee, plug it in to any powered XBee socket. An XBee board that allows you to communicate with the XBee, such as the [XBee Explorer](https://www.sparkfun.com/products/11812) or [SimpleRTK2B](https://www.ardusimple.com/simplertk2b/), is useful, but not necessary.

### Step 1: Connect to the XBee Hotspot
Using your phone or PC, connect to the ESP32's WiFi Hotspot which will be called `ESP_XBee_XXXXXX` where `XXXXXX` are some random numbers/letters unique to your device.

### Step 2: Browse to the Configuration Page
Open your browser and navigate to http://192.168.4.1/. You should see a page similar to:

![Config page](https://i.imgur.com/IJau4b1.png)

### Step 3: Configure WiFi
Enable the WiFi section, press Scan to search for networks, choose your home WiFi network (or phone hotspot) and enter the password.

_The ESP32 does not have very good WiFi reception, so make sure you are relatively close to the network you are connecting to, especially when indoors, to avoid problems._

Press the Submit button, and follow the instructions on screen. You may need to reconnect to the ESP32 XBee hotspot after it restarts.

The WiFi section will now show its connection status:

![WiFi connection status](https://i.imgur.com/IwY6MzY.png)

If it shows that it is connected, you may now switch your phone/PC back to your home network, and use the IP address shown in blue to access the ESP32 XBee.

#### Alternatively
If you are connected to the device using a serial terminal, the device will output information about its WiFi connection.

```
$PESP,WIFI,STA,CONNECTING,S10,P*71
$PESP,WIFI,STA,CONNECTED,S10*4C
$PESP,WIFI,STA,IP,192.168.43.100/24,192.168.43.1*5D
```

The new IP address will be the first address in the 3rd line as above, i.e. `192.168.43.100`.

### Step 4: Improve Security
#### Hotspot
To prevent others from accessing your ESP32 XBee, you may want to adjust the settings of the WiFi hotspot section.

There are three ways to do this:
1. Change from Open security to WPA/2-PSK and enter a password (recommended).
2. Hide the SSID by toggling the Hidden setting. _This will not prevent connections, but will hide the hotspot from WiFi scans on other devices._
3. Disable the hotspot entirely by toggling the WiFi hotspot section. _You will not be able to access the ESP32 XBee if there is a problem with it's connection to your home WiFi network, unless you perform a [Full Reset](#full-reset)._

![WiFi hotspot settings](https://i.imgur.com/EJlXnWu.png)

#### Configuration
If you would like to prevent others on your home network from modifying the ESP32 XBee configuration, you can also adjust the settings of the Admin section.

You can choose between only allowing devices connected to the hotspot, or a username/password.

![Admin settings](https://i.imgur.com/AtmOclK.png)

These settings will have no effect on access to the data sockets or NTRIP caster, which will still be available to all devices on the network.

### Step 5: Set-up Protocols
You can now proceed to configure the available protocols.

_Do not enable all protocols at once. The ESP32 is not able to handle an unlimited amount of open sockets/connections, so only enable the protocols you are actually using._

The small color selector beside each section's toggle button will determine the color of the RGB LED on the ESP32 XBee for that feature, so that you can keep track of its status. Setting the color to black will disable the LED for that feature. Typically, a fading LED means the feature is working correctly/connected, while a blinking LED or no LED means the feature is awaiting a connection or could not connect to its target.

### Step 6: Start Using!
Your ESP32 XBee is now fully configured!

#### Full Reset
If you ever experience any problems and are unable to connect to the device, you can hold the BOOT button for 5 seconds and the ESP32 will be reset to its default configuration.

![BOOT button location](https://i.imgur.com/TgarcLD.png)

If this procedure does not work for any reason, another way to perform a full reset is to follow the [Firmware Update](https://github.com/nebkat/esp32-xbee/wiki/Firmware-Update) procedure, including the `wipe_config.bin` file where applicable.