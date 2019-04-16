# Hardware Components
## Microcontroller
WeMOS D1 mini.  Jaycar only had a duinotech wifi mini esp8266 main board so I purchased that.  All the esp8266 modules appear equivalent.

## Sensors
* **DHT11 Temperature and Humidity**
  * Precision integer only.  Range 0-50 degrees, and 20-80% humidity.
  * The DHT22 is an improved version with greater sensing range, higher accuracy, and precision to 1 decimal place.
* **Infrared motion detector**
* (proposed) light intensity for day/night detection
* (proposed) sound for context detection
* (proposed) EM (wifi/4G) for device detection, EM source detection, EM power
* (proposed) Cyber for house computer network situational awareness

## Actuators
* (proposed) open/close blinds
* (proposed) open/close garage  - but check security first
* (proposed) set automatic sprinklers to rain mode on/off

## Raspberry Pi
* runs MQTT broker software
* runs custom processing of sensor readings to create statistics and alerts
* logs all readings for medium-term storage

# Main Software Components:
* Python3 and Python editor (I chose the excellent PyCharm IDE)
* Mosquitto MQTT library
* ESPEasy firmware for ESP8266 microcontroller

