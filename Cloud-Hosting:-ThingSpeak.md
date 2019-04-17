# ThingSpeak Web Interface
Decided to use ThingSpeak as a Cloud-based solution where we will send a subset of our data for viewing from anywhere on any device.

Each [ThingSpeak](https://thingspeak.com/channels/752701/private_show) user has their own channels for storing data.
It was setup as per [these instructions](https://www.letscontrolit.com/wiki/index.php/EasyProtocols).
On the free tier, data can only be sent to Thingspeak at a maximum rate of once every 15 seconds.  Instead I setup for much more infrequently (every 5 minutes).  Each user is given a write API key which they send with the data as a form of authorisation.

![ThingSpeak screenshot](img/thingspeak_screenshot_edit.png)

ThingSpeak is associated with MathWorks.com, and hence all the Matlab analysis tools are available (at a cost).  You can also do some [custom views](https://learn.sparkfun.com/tutorials/photon-remote-water-level-sensor/setting-up-the-thingspeak-channels) such as a good looking “Gauge” for viewing readings

# Thingspeak Android Widget
Thingspeak also offer an "[IoT Thingspeak Monitor widget](https://play.google.com/store/apps/details?id=ua.livi.thingspeakmonitor&hl=en_AU)".  It needs to be configured with the user's Read API key and channel number, and then all sensor readings are available on your mobile phone :-)

# Thingspeak APIs
Thingspeak also offer programmatic ways to interact with data.  Using the REST API or the MQTT broker, a program can read or write data to their platform.

