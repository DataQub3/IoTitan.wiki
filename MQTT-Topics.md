# MQTT Topic Structure
We used [recommendations](https://www.hivemq.com/blog/mqtt-essentials-part-5-mqtt-topics-best-practices/) of topic structure to ensure scalability of the system.  We chose a structure in a hierarchy from large to small, i.e. organisation, locations, sublocations, and then a unique sensor name.

Unfortunately, the cloud service ThingSpeak enforces a very specific topic structure requiring the ThingSpeak APIKey string and channel number to be inserted at specific parts of the topic structure.  This makes it virtually impossible to use a standard MQTT Bridge to publish our sensor data to ThingSpeak as topics can't be mapped arbitrarily (whole branches can).  Instead we use the more flexible REST API for publishing topics of interest.

![topic structure image](img/topic_structure_crop.png)