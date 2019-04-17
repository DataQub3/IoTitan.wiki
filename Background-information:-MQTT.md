# MQTT
MQTT (message queuing telemetry transport) is a is a pub-sub (publish-subscribe), store and forward, M2M (machine to machine) communication protocol. It is described practically [here](https://hackaday.com/2016/05/09/minimal-mqtt-building-a-broker/) with a number of articles including power and security.  According to the article, the most widely used MQTT broker is Mosquitto.

MQTT enables a scalable IoT architecture because you can add many more sensor nodes, all of which publish data to the same MQTT broker.  You can also add as many subscribers as you want, e.g. for custom processing of the sensor data or for logging.  The brokers can handle buffering, user subscriptions, and security.  For our purposes, we can also control what gets sent to the ThingSpeak Cloud service and at what data rate.

## Terminology
* Brokers: are the central point of MQTT network.
* Clients: everything else is a client, either as a publisher of data, such as a temperature sensor, or as a subscriber to data, such as a graphing application.
* Topics: data is arranged in topics, such as home/living_room/temperature or home/living_room/lights.  Publishers publish to those topics, and the broker then forwards that data to all subscribers of that topic

## Security
Recommendations:
* some MQTT brokers (such as Mosquitto) are completely open in their default configuration
* minimum security is enabling username and password.  However, since MQTT transfers those details in the clear, ensure SSL is also used.
* better is to use X509 certificates
* enable permissions on each topic to specify who has access to each topic
* Make use of a VPN between sites to avoid exposing an MQTT server to the wider internet

Probably best is to avoid using internet connection for IoT data.  I.e. all sensors and MQTT broker are on your encrypted local wifi network, and hence protected from simple eavesdropping.

## Mosquitto MQTT Library on a Raspberry Pi
* Install Raspbian-stretch-lite
* update to most recent mosquitto and mosquitto-clients
* I set a static IP address in /etc/dhcpcd.conf so the MQTT broker is always available on the same IP address
* test the mosquitto server on the command line by running "mosquitto_sub" and "mosquitto_pub" to subscribe and publish to a topic respectively.
* Wildcards can be used to subscribe to multiple topics
  * “+” means anything in that one hierarchy step
  * “#” means match anything below
* Note: -v option for verbose mode also prints the name of the topic + values
* QoS: MQTT support QoS so that if a client disconnects, it will catch up on all messages when it reconnects. However, both the publisher and subscriber need QoS level 1 or 2.  Thingspeak only allows level 0, so we can't use it.  Three requirements to use QoS: set QoS level, each client needs to have an already-registered ID, and lastly set the clean_slate flag off.
* A GUI can use MQTT directly such as:
  * MQTT Dashboard Android app.  It looks good as a home automation app for controlling devices as well as displaying values.
  * Thingspeak MQTT
  * run a local webserver and use javascript functions to subscribe or publish to MQTT channels
  * use a real home automation product for internal networks which communicates via MQTT.

[This article](https://learn.adafruit.com/diy-esp8266-home-security-with-lua-and-mqtt/configuring-mqtt-on-the-raspberry-pi) says how to setup mosquitto on a RPi and also how to subscribe to one of the MQTT channels and process the data to set alarms on AdaFruit.IO.  Detailed configuration options for authentication and encryption are [here](https://www.eclipse.org/mosquitto/man/mosquitto-conf-5.php).

