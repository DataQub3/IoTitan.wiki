# Setup Method for Microcontroller and Temperature Sensor
We want the microcontroller to run the ESPEasy firmware.  That firmware has inbuilt support for a number of sensors including single-pin-data temperature sensors.  It also supports a webserver for configuration and displaying sensor values.  The microcontroller has a wifi module for easy connection to our network.

Setup steps:
* Make a wiring diagram.  Do the wiring on a breadboard for testing.
* Provide power to all components
* Microcontroller board setup:
  * Flash with espEasy firmware
  * Configure wifi to connect to our home network
  * Configure the default webserver.  Test availability from a different computer
  * Configure to read temp and humidity from the correct pins
  * Configure to display readings on a webpage
Each of the steps are described below.

## Wiring Diagram
See [this](https://randomnerdtutorials.com/esp8266-dht11dht22-temperature-and-humidity-web-server-with-arduino-ide/)  diagram.  Do we need pull up resistors? According to Adafruit [documentation](https://cdn-learn.adafruit.com/downloads/pdf/dht.pdf) we should.

## Sensor Power
Simply connect a USB cable to the microcontroller USB port to provide power. Done.
Future TODO (if required):
* Sleep mode could be useful to save power when running on batteries.
* The esp8266 supports sleep mode.  
  * Need to wire up D0 to the reset pin (check that), or else it will never wake up again
  * Problem is that the ESP8266 reboots to its initial state.  Sometimes you want to save state.  To do that, before sleeping, publish something to a “momento” channel with the retain flag.  Then, upon reboot, read that value back.
  * Interesting that the sensor DHT11 will still draw lots of power, even if the ESP8266 is sleeping.  A solution is “power the peripherals through a PNP transistor or P-MOSFET and turn that transistor on using a GPIO pin on the node”.

## ESP8266 Flash
I followed [these](https://www.letscontrolit.com/wiki/index.php/Basics:_Connecting_and_flashing_the_ESP8266) instructions and downloaded a recent version of [espEasy](https://github.com/letscontrolit/ESPEasy/releases?after=mega-20180319) v2.0 firmware, and flashed using the Windows program supplied with the firmware.
FlashESP8266.exe -> load ESP_Easy_v2.0-20180316_normal_ESP8266_4096.bin
Flash was successful.  Power off/on.

Initially I had hoped to use the Arduino desktop app to flash espEasy firmware onto the microcontroller.  Advantages are already being familiar with the Arduino desktop, and also the flexibility to modify firmware source code in Arduino desktop before reflashing onto the microcontroller.  Unfortunately I couldn't get that to work, hence why I just used the windows flash utility instead.  Arduino instructions are [here](https://www.letscontrolit.com/wiki/index.php?title=Tutorial_Arduino_Firmware_Upload). Choose the board to be the WeMos D1 R1 since it is compatible with our duinotech wifi mini ESP8266 (according to [this project](https://diyodemag.com/projects/part_one_connecting_the_dots)).  However, there were too many compilation errors.  These are probably due to standard Arduino libraries requiring patching and hence being incompatible with espEasy.

## ESP8266 Configuration
Setup wifi using [these](https://www.letscontrolit.com/wiki/index.php?title=EasySetup) instructions.  Configured the webserver using [these](https://www.letscontrolit.com/wiki/index.php?title=ESP_Easy_web_interface) instructions.
I need to read about I2C, SDA and SCL (all unused here).
Devices Page:
* Added a DHT11 Temp and Humidity sensor
* Set it to pin D3 (GPIO-0)
* The reading is 23 degrees and 50% humidity as shown on the webpage
* http://<ip of esp8266>/devices

ESPEasy firmware [supports](https://www.letscontrolit.com/wiki/index.php/Mini_Dashboard) custom webpages for device, so you can view their status nicely, and even do actions such as turning lights on or off.  It is like a very simply home automation system if you don’t want to go to a full blown system such as domoticz.  I am not worrying about that for now.

