# Components
## Microcontroller
WeMOS D1 mini.  Jaycar only had a duinotech wifi mini esp8266 main board so I purchased that.  All the ESP8266 modules appear equivalent.  Use ESPEasy firmware.

## Sensors
* **DHT11 Temperature and Humidity**: [datasheet](doc/XC4520-DHT11-Temperature-and-Humidity-Sensor-Module.pdf)
  * Precision integer only.  Range 0-50 degrees, and 20-80% humidity.
  * I should have purchased the DHT22 which is an improved version with greater sensing range, higher accuracy, and precision to 1 decimal place.
* **PIR XC-4444 Passive Infrared motion detector**: [datasheet](doc/XC4444-dataSheetMain.pdf)
* (proposed) light intensity for day/night detection

## Actuators
* (proposed) open/close blinds
* (proposed) open/close garage  - but check security first
* (proposed) set automatic sprinklers to rain mode on/off

## Raspberry Pi
* Raspbian Operating System
* Mosquitto MQTT library, Paho MQTT client library
* runs IoTitan software from this repository
  * custom processing of sensor readings to create statistics and alerts
  * log all readings for medium-term storage
* Prerequisite: Python3 and editor (e.g. PyCharm IDE)
