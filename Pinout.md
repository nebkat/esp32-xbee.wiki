The ESP32 XBee was designed to conform to the standard set of XBee pins as found on official devices. Because of this there are a number of named pins on the board that might only be relevant on a fully featured XBee programming board, such as the [XBee Grove Development Board](https://www.digikey.com/products/en?mpart=76000956&v=602).

I am currently designing an XBee proxy board that has both a plug and a socket to add the full functionality of the Grove to existing devices (such as SimpleRTK2B) in a much smaller form factor.

![ESP32 XBee Pinout](https://i.imgur.com/mjqNXxb.png)

## Pin
Physical pin number.

## Mode
#### EN
Enable pin, resets the ESP32 when pulled low. Connected to the RESET button on XBee programming boards. See also [Right Jumper](#right-jumper).

#### BOOT
Boot mode pin, decides whether to boot into firmware download mode or normal mode. Connected to the BOOT button on the ESP32 XBee. See also [Left Jumper](#left-jumper).

#### Autoflashing
Autoflashing is the ability of the ESP32 XBee to be automatically reset into firmware download mode when requested by a PC. It is a useful feature when developing for the ESP32, as it removes the need to press buttons every time you want to upload new firmware. See also [Jumpers](#jumpers).

## 3V3/GND
Power supply pins. The XBee socket must be capable of providing at least 500mA to the ESP32 XBee.

## GPIO
General purpose input/output pins, as numbered by the ESP32.

Pins 18 (`GPIO39`) and 20 (`GPIO36`) are input only pins.

## I2C
Standard XBee I2C pins.

_Not currently used in this firmware, but can be configured to any other pins as needed._

## UART
Standard XBee main and auxiliary UART pins.

#### UART0
`U0TX` and `U0RX` are the main communication ports for the board.

The flow control pins `U0DTR`/`U0RTS`/`U0CTS` are normally disabled and instead connected to the board [Jumpers](#jumpers).

#### UART1
_Not currently used in this firmware, but can be configured to any other pins as needed._

## RGB LED
ESP32 XBee specific RGB status LED, active low. Red = `GPIO21`, Green = `GPIO22`, Blue = `GPIO23`.

## LEDs
Standard XBee status LEDs.

#### RSSI
WiFi connection strength indicator, active high. Shines brightest when connection is good.

#### SLEEP
Device status indicator, active low. _Not currently used in this firmware._

#### ASSOC
Associate indicator, active high. _Not currently used in this firmware._

## Buttons
Standard XBee buttons.

#### Reset
XBee reset button found on most XBee programming boards.

#### Commissioning
Used for pairing XBees to a network. _Not currently used in this firmware._

## Jumpers
There are two solder jumper connections on the ESP32 XBee, both used for [autoflashing](#autoflashing).

Neither jumper has any effect on the SimpleRTK2B as it does not have any connections except for power and TX/RX.

To disconnect the jumpers, simply scrape away the connection between the top and bottom with a sharp object, such as a pair of tweezers. To reconnect, apply some solder with a soldering iron to the two exposed pads.

#### Left Jumper
The left jumper connects the `DTR` pin of the XBee programming board to the [`BOOT`](#boot) pin of the ESP32.

#### Right Jumper
The right jumper connects the `RTS` pin of the XBee programming board to the [`EN`](#en) pin of the ESP32.
