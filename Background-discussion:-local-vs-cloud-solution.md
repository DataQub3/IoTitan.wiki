# Introduction
There are pros and cons to hosting an IoT sensor logging system (or home automation system) locally versus in the cloud.

Several good open source (IoT) home automation solutions exist.  Since the software is open source you can install it locally on a server, or on a VM in the cloud.  [Here](https://randomnerdtutorials.com/9-home-automation-open-source-platforms-for-your-projects/) is a summary of them.

In contrast, Google have a summary of [their cloud-based IoT solution](https://cloud.google.com/solutions/iot-overview) and all the components required.

Ideally, all sensor values would be viewable in the Google Home App where I have other things such as lights configured.  However that doesn’t appear possible?

# Cloud Hosted
Many cloud providers exist.  Examples are:
* Google Cloud IoT = free tier
* Adafruit IO = free tier
* Cayenne = free tier
* Thingspeak = free tier. 
* Ubidots = no free tier.  Good visuals.

## Pros
* Remote access
* Sysadmin reduced
* Scalability of data and processing

If data is hosted in the cloud then it is available from anywhere.  Other things taken care of for us are backups, redundancy, server hardware, and power 24x7.  Also, if we add sensors to something outside of our house, e.g. to a holiday home, then all data can still be logged to the same cloud service.  Lastly, cloud providers often have great infrastructure for data processing in a scalable way.  E.g. support for PySpark and data visualisation.

## Cons
* Security
* Cost
* Lack of flexibility

The downside of cloud hosting is that we are sending our data outside our network where it could potentially be read by anyone.  Hence we have to be more careful to design in proper privacy and security.  Secondly, cloud hosting can be expensive depending how much data you have and how many processing services you use (of course buying extra hardware for local hosting can also be expensive).  Thirdly you are often limited to the software services offered by that provider, e.g. MathWorks for ThingSpeak.

## Decision
I have chosen Thingspeak for now due to a couple of good recommendations and their generous free tier. One guy in the comments says he has a Thingspeak account but has a gateway device which means he doesn’t send more messages than the free Tier allows.   Home sensors go to a MQTT Broker.  Then mqspeak script sends a subset of the data to Thingspeak.  Interesting quote: “In the past I tried using software to locally store and display MQTT data right on the Raspberry Pi, but found it to be a PITA to set up, and prone to breakage”.  See [this article](https://www.mikronauts.com/internet-of-things-iot/) for a thingspeak tutorial.  Thinkspeak provide their own [sample scripts](https://au.mathworks.com/help/thingspeak/continuously-collect-data-and-bulk-update-a-thingspeak-channel-using-a-raspberry-pi-board.html) for bulk updating channels with stored data.

# Locally Hosted
Any locally hosted service could also be hosted on a Virtual Private Server (VPS) somewhere in the cloud.  However, since this is a hobby project I would like to avoid such costs.  Best of both worlds is to locally host most functionality (for security, for flexibility in trying different software, and cost), and then forward a subset of readings to ThingSpeak in the Cloud so those readings are available from anywhere.

Locally hosted systems which could run on a Raspberry Pi include:
* Thingsboard = open source
* Mosquitto = open source MQTT broker
* [Domoticz](https://www.letscontrolit.com/wiki/index.php?title=Tutorial_Domoticz_Switch) = Home automation system
* [OpenHAB](https://www.letscontrolit.com/wiki/index.php?title=Tutorial_OpenHAB_Switch) = Home automation system
* [EasyIOTCloud](https://www.instructables.com/id/ESP8266-WiFi-DHT22-Humidity-Sensor/)

Could make a simple web page like [this](https://randomnerdtutorials.com/esp8266-dht11dht22-temperature-and-humidity-web-server-with-arduino-ide/).
