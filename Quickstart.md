# Quickstart Instructions for ESP8266 Microcontroller and DHT11/22 Temperature sensor direct to Thingspeak

1. Connect ESP to DHT11 or DHT22 temperature and humidity sensor
    1. 3.3V (on ESP) to + (on DHT22)
    2. GND to -
    3. D7 to data
2. Power ESP with microUSB cable connected to a Windows machine
3. Flash ESP with ESPEasy firmware
    1. download [espEasy](https://github.com/letscontrolit/ESPEasy/releases?after=mega-20180319) v2.0 firmware, unzip
    2. on Windows machine, run FlashESP8266.exe to load ESP_Easy_v2.0-20180316_normal_ESP8266_4096.bin
    3. power ESP off/on
4. Configure wifi
    1. ESP acts as an AccessPoint during this part of setup.  Connect to ESP using a phone or tablet.  Connect the phone to a wifi network named "ESP_Easy_0" using password "configesp"
    2. you phone should open a setup wizard screen to enable the ESP to connect to your real home Wifi network
    3. then connect to "ESP_Easy_0" one more time and it should print the address of the ESP to the screen, e.g. 192.168.1.15
5. Configure webserver
    1. use any web browser on your network to connect to the ESP, Type "http://address-of-ESP" into your browser address bar, e.g. http://192.168.1.15 (if the connection times out, try restarting the ESP again)
    2. the web configuration page for the ESP should be displayed.
    3. On "Devices" page add a DHT11 (or DHT22) Temp and Humidity sensor; set 1st GPIO to D7; set delay = 30 seconds; select the enabled check box.
    4. the temperature and humidity readings are shown on the page accessible on the network as http://address-of-ESP/devices :-)
6. Send readings ThingSpeak
    1. sending readings to a Cloud service such as Thingspeak means you can access the readings from anywhere, plot them, ...
    2. sign up at thingspeak.com, and get your channelID and writeAPI key
    3. configure ESP to use Thingspeak at http://address-of-ESP/controllers
    4. protocol=Thingspeak; Locate controller=use hostname; hostname=api.thingspeak.com; APIKey/password=\<your Thingspeak write API key\>; enabled=checked
    5. at thingspeak.com, go to "channel settings" tab and enable "Field 1" and "Field 2".  Then your temperature and humidity readings should start to populate a graph.
