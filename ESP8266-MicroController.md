# Setup Method for Microcontroller and Temperature Sensor
ESPEasy firmware on the microcontroller has inbuilt support for a number of sensors including single-pin-data temperature sensors.  It also runs a webserver for configuration.  The microcontroller has a wifi module for easy connection to networks, and hence it is hugely popular.

The following setup steps are described in sections below:
1. Wiring and power
2. Flash with ESPEasy firmware
3. Configure wifi
4. Configure webserver

## Wiring and Power
See [this](https://randomnerdtutorials.com/esp8266-dht11dht22-temperature-and-humidity-web-server-with-arduino-ide/)  diagram.  According to Adafruit [documentation](https://cdn-learn.adafruit.com/downloads/pdf/dht.pdf) we should also use a pull up resistor, however I have not done so. Power is supplied via a micro USB cable.

Future possibility to enable battery operation:
* Sleep mode could be useful to save power when running on batteries.
* The esp8266 supports sleep mode.  
  * Need to wire up D0 to the reset pin, or else it will never wake up again
  * the ESP8266 reboots to a blank state without knowledge of previous sensor readings.  To save state before sleeping, publish something to a “momento” channel with the retain flag.  Then, upon reboot, read that value back.
  * the temperature sensor still draws power when the ESP8266 is sleeping.  A possible solution from a forum is: “power the peripherals through a PNP transistor or P-MOSFET and turn that transistor on using a GPIO pin on the node”.

## ESP8266 Flash
I followed [these](https://www.letscontrolit.com/wiki/index.php/Basics:_Connecting_and_flashing_the_ESP8266) instructions and downloaded a recent version of [espEasy](https://github.com/letscontrolit/ESPEasy/releases?after=mega-20180319) v2.0 firmware, and flashed using the Windows program supplied with the firmware.
FlashESP8266.exe -> load ESP_Easy_v2.0-20180316_normal_ESP8266_4096.bin
Flash was successful.  Power off/on.

Note on using Arduino desktop for flashing.  This seems like a better solution because of familiarity with the Arduino desktop, and also the flexibility to modify firmware source code before reflashing onto the microcontroller.  Unfortunately it is notoriously difficult to get working.  Arduino instructions are [here](https://www.letscontrolit.com/wiki/index.php?title=Tutorial_Arduino_Firmware_Upload). Choose the board to be the WeMos D1 R1 since it is compatible with our duinotech wifi mini ESP8266 (according to [this project](https://diyodemag.com/projects/part_one_connecting_the_dots)).  However, there were too many compilation errors.  These are probably due to standard Arduino libraries requiring patching and hence being incompatible with ESPEasy.

## ESP8266 Configuration
Setup wifi using [these](https://www.letscontrolit.com/wiki/index.php?title=EasySetup) instructions.  Configured the webserver using [these](https://www.letscontrolit.com/wiki/index.php?title=ESP_Easy_web_interface) instructions.
Webserver Devices Page:
* Added a DHT11 Temp and Humidity sensor
* Set it to pin D3 (GPIO-0)
* The readings are shown on the page accessible on the network as http://<ip of esp8266>/devices

ESPEasy firmware [supports](https://www.letscontrolit.com/wiki/index.php/Mini_Dashboard) custom webpages for device, so you can view their status nicely, and even do actions such as turning lights on or off.  It is like a very simply home automation system if you don’t want to install a whole system.
