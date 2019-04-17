# MQTT Topic Structure
We used [recommendations](https://www.hivemq.com/blog/mqtt-essentials-part-5-mqtt-topics-best-practices/) of topic structure to ensure scalability of the system.  We chose a structure in a hierarchy from large to small, i.e. organisation, locations, sublocations, and then a unique sensor name.

Unfortunately, the cloud service ThingSpeak enforces a very specific topic structure requiring the ThingSpeak APIKey string and channel number to be inserted at specific parts of the topic structure.  This makes it virtually impossible to use a standard MQTT Bridge to publish our sensor data to ThingSpeak as topics can't be mapped arbitrarily (whole branches can).  Instead we use the more flexible REST API for publishing topics of interest.

![topic structure image](img/topic_structure_crop.png)

# MQTT Implementation
As per the [architecture diagram](https://github.com/tadpoles/IoTitan), some software runs on the microcontroller, some the the Raspberry Pi and some in the Cloud.  We run the MQTT Broker on our Raspberry Pi.  The simple configuration for initial testing subscribes to all topics:

``mosquitto_sub -h localhost -v -t "#"``

On WeMos D1 Mini running the ESPEasy firmware add a controller and specify it uses the OpenHAB MQTT Protocol (since it is the closest option to Mosquitto MQTT).  Set the controller IP address to that of the Raspberry Pi, and port 1883.  Set the subscribe abd publish formats such as “%sysname%/%tskname%/%valname%”, e.g. valname is “Temperature”.

I have setup ESPEasy to send updates every 30 seconds from the sensor. Hence the RPi receives those updates.  Next we setup some MQTT subscribers to use the data.

## MQTT Logger
The aim is to log all sensor readings to a file for later analysis. To make this robust, I turned it into a systemd script with all output going to syslog.  The advantages are:
* auto-restart of service if it crashes
* log rotation of syslog to avoid disk space running out
* a timestamp is added to each message

The logged data in syslog can be accessed easily using command (as described [here](https://stackoverflow.com/questions/37585758/how-to-redirect-output-of-systemd-service-to-a-file)):

``sudo journalctl -u mqtt_logger``

 The systemd script simply has stdout and stderr set to syslog as described [here](https://www.raspberrypi.org/documentation/linux/usage/systemd.md), and syslogIdentifier = mqtt_logger.  Copy the service file to /etc/systemd/system.  Then use systemctl to start it.

## MQTT Processor
The processor should aggregate the sensor readings, and produce statistics every 5 minutes (or as required).  Publish the statistics to a “stats” MQTT topic.  Another processor detects alerts.

## Bridge
The “stats” topic should be bridged to the ThingSpeak cloud service.  Since stats are only published infrequently, it should be OK for the free tier.

### ThingSpeak REST API
I wrote a short Python script to publish data to ThingSpeak via its REST API.  Initially the script didn't work, and I was getting frustrated when the Python script did not execute all the code, but rather seemed to skip parts of functions.  To solve the issue I tried ensuring the code was correct:
* ran pycodestyle to check code versus the pep8 style
* since that didn't work I even resorted to installing an IDE!  I found PyCharm to be excellent for highlighting syntax, automatic code completion, and debugging.

Finally I realised errors in my code were raising exceptions which I did not catch, so were instead handled by a wrapper library which [silently passed](https://stackoverflow.com/questions/52426852/paho-mqtt-python-client-no-exceptions-thrown-just-stops) them all!  That library was the Paho MQTT library.  In its defence, I should have implemented the "on_log" method to view exception messages caught by that library.

Once exceptions were logged, all bugs were easy to fix.  To debug the REST API, a good test site is http://httpbin.org which you can send a HTTP POST and see what exactly was sent.

The python script is called "mqtt_bridge_thingspeak.py" and using a systemd service file, stderr is logged to syslog.  To view syslog, run:

``sudo journalctl --output=verbose -t "mqtt_bridge_thingspeak" | head -100``

Both the SYSLOG_IDENTIFIER and _SYSTEMD_UNIT are set to "mqtt_bridge_thingspeak" in syslog.  Hence both options “-t” and “-u” should work to filter syslog messages.  To ensure services start in correct order, “After=mosquitto” was put into each of the MQTT processor service files.

### MQTT Bridge to Thingspeak
Initially I tried setting up an MQTT bridge to Thingspeak.  That would involve configuring the Mosquitto MQTT Broker on the Raspberry Pi to bridge with the Thingspeak MQTT Broker.  However, I couldn't get it to work because Thingspeak expects a certain topic structure with the APIKey included at the end, otherwise messages are rejected.  But Mosquitto does not support a complete mapping of topic structure required.  You can map branches, but not append the APIKey!  Some instructions [here](https://au.mathworks.com/help/thingspeak/use-desktop-mqtt-client-to-publish-to-a-channel.html) and [here](https://community.thingspeak.com/forum/thingspeak-api/mqtt-connection-to-thingspeak-from-local-mosquitto-broker-not-authorized/) were tried unsuccessfully.

To fix these issues I could have generated topics from sensors specifically for ThingSpeak.  That seems wrong, because the viewer should not dictate the data format.  Hence I instead tried a different approach - using mqspeak from the mqopen project.  However, I couldn't get it to run and the project does not appear supported anymore.  Hence I decided to write the bridge myself using the Thingspeak REST API as described above.
