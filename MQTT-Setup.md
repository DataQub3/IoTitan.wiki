# MQTT Setup Instructions
As per the [architecture diagram](https://github.com/DataQub3/IoTitan), the MQTT setup requires configuration of  the microcontroller, the Raspberry Pi and the Cloud service.

## Microcontroller
Access the configuration at http://\<ip of microcontroller\>/contollers.  Add a controller with settings:
* OpenHAB MQTT Protocol (since it is the closest option to Mosquitto MQTT)
* IP address of the Raspberry Pi
* port 1883
* remove the forward slash from the start of the subscribe and publish formats
* at http://\<ip of microcontroller\>/ configure the name of the microcontroller to match the desired MQTT topic structure
* at http://\<ip of microcontroller\>/devices configure each device name to match the desired MQTT topic structure
* ensure the "send to controller" option is ticked
* set "delay" to desired frequency, e.g. 30 or 60 seconds.  This ensures readings are sent periodically.  For a switch such as a PIR detector, a reading is sent on switch state change in addition to periodically.
* Note: IoTitan **assumes** each sensor sends readings periodically to enable statistics.  The above steps ensures this is so.


## Raspberry Pi
* install the 3rd party Mosquitto MQTT software and run the service
* **MQTT Logger**: aim is to log all sensor readings to a file for later analysis.  It is run as a systemd service with output going to syslog.  Hence we get auto log rotation and time-stamped messages.

```
cd; mkdir git; cd git 
git clone https://github.com/DataQub3/IoTitan.git
cd IoTitan
sudo cp mqtt_logger.server /etc/systemd/conf.d/
sudo systemctl enable mqtt_logger
sudo systemctl start mqtt_logger
```

The systemd script has stdout and stderr set to syslog as described [here](https://www.raspberrypi.org/documentation/linux/usage/systemd.md). The logged data in syslog can be accessed using (as described [here](https://stackoverflow.com/questions/37585758/how-to-redirect-output-of-systemd-service-to-a-file)):

``sudo journalctl -u mqtt_logger``

* **MQTT Processor Statistics**: aggregates sensor readings to produce statistics.  It is run periodically using cron.
```
crontab -e
Add following line to user Pi's crontab to run the script every 5 minutes
/5* * * * * *   /usr/bin/python3 /home/pi/git/IoTitan/mqtt_processor_stats.sh  
```
mqtt_processor_stats.py **assumes** each reading is numeric and hence publishes an average value for each topic from its input data. In the above example it is run every 5 minutes, so a 5 minute average is calculated.

* **MQTT Bridge to Thingspeak via REST API**: to bridge topics to the ThingSpeak cloud service we use a custom script which ensures the service is only used as per the free tier.  You can edit mqtt_bridge_thingspeak.py to set the update frequency.  It is **mandatory** to edit the example configuration file "iotitan.conf.example" and save it under another name after entering your Thingspeak channel number, write API key, and a mapping from MQTT topics to Thingspeak fields.

```
cd git/IoTitan
cp mqtt_bridge_thingspeak.service /etc/systemd/conf.d/
sudo systemctl enable mqtt_bridge_thingspeak
sudo systemctl start mqtt_bridge_thingspeak
```

The systemd service output is logged to syslog.  To view syslog, run:

``sudo journalctl --output=verbose -t "mqtt_bridge_thingspeak" | head -100``

Both the SYSLOG_IDENTIFIER and _SYSTEMD_UNIT are set to "mqtt_bridge_thingspeak" in syslog.  Hence both options “-t” and “-u” should work to filter syslog messages.  To ensure services start in correct order, “After=mosquitto” was put into each of the MQTT processor service files.

* **Multiple MQTT Bridges to Thingspeak**: a current limitation of Thingspeak is supporting only 8 readings per Thingspeak channel.  To send more than 8 readings you need more than one channel.  The IoTitan bridge "mqtt_bridge_thingspeak.py" in this project sends readings to a single channel.  So, the answer is to run multiple IoTitan bridges.  Each bridge has its own configuration file, e.g. run "python3 mqtt_bridge_thingspeak.py --config my.conf".  The file "my.conf" should define the MQTT topics to subscribe to.  This second bridge can be run as a service by creating the appropriate service file.

## Cloud Service
Sign up to the free tier of thingspeak.com.
Configure a channel for receiving readings from IoTitan.  More information is [here](./Cloud-Hosting:-ThingSpeak)

## Background Info

### Debugging ThingSpeak REST API
The script to publish data to ThingSpeak via its REST API initially didn't work. It did not execute all the code, but rather seemed to skip parts of functions.  To solve the issue I tried ensuring the code was correct:
* ran pycodestyle to check code versus the pep8 style
* since that didn't work I resorted to installing an IDE.  PyCharm was useful for highlighting syntax, automatic code completion and debugging.

Any error in my code was raising an exception which I did not catch, so were instead handled by a wrapper library which [silently passed](https://stackoverflow.com/questions/52426852/paho-mqtt-python-client-no-exceptions-thrown-just-stops) them all!  That library was the Paho MQTT library.  In its defence, I should have implemented the "on_log" method to view exception messages caught by that library.

Once exceptions were logged, all bugs were easy to fix.  To debug the REST API, a good test site is http://httpbin.org which you can send a HTTP POST and see what exactly was sent.


### (Not used) MQTT Bridge to Thingspeak via MQTT API 
Initially I tried setting up an MQTT bridge to Thingspeak.  That would involve configuring the Mosquitto MQTT Broker on the Raspberry Pi to bridge with the Thingspeak MQTT Broker.  However, I couldn't get it to work because Thingspeak expects a certain topic structure with the APIKey included at the end, otherwise messages are rejected.  But Mosquitto does not support a complete mapping of topic structure required.  You can map branches, but not append the APIKey!  Some instructions [here](https://au.mathworks.com/help/thingspeak/use-desktop-mqtt-client-to-publish-to-a-channel.html) and [here](https://community.thingspeak.com/forum/thingspeak-api/mqtt-connection-to-thingspeak-from-local-mosquitto-broker-not-authorized/) were tried unsuccessfully.

To fix these issues I could have generated topics from sensors specifically for ThingSpeak.  That seems wrong, because the viewer should not dictate the data format.  Hence I instead tried a different approach - using mqspeak from the mqopen project.  However, I couldn't get it to run and the project does not appear supported anymore.  Hence I decided to write the bridge myself using the Thingspeak REST API as described above.
