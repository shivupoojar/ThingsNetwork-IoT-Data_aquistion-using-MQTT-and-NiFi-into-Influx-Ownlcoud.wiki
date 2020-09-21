**Installing Apache Nifi and Data pipelines**
This manual focuses on installing Apache Nifi using docker and constructing data pipeliens for archiving IoT sensor data from ThingsNetwork Server

**Installing Apache Nifi**

Apache nifi can installed using docker image[(Docker hub link for the image)](https://hub.docker.com/r/apache/nifi)
```
docker run --name nifi -p 8080:8080 -d --restart -v ~/nifi/puhatu:/tmp/puhatu unless-stopped apache/nifi:latest

```


Overall flow of activities to insert a data into influxdb from ThingsNetwork Server:
- Consume MQTT topics from ThingsNetwork Server
- Read sensor data from MQTT topic(Which is in json format)
- Reformat the data acording to Influxdb Line protocol format
- Finally, insert data in to influxdb

Apache Nifi pipeline for the above mentioned flow of activities:

![](https://github.com/shivupoojar/ThingsNetwork-IoT-Data_aquistion-using-MQTT-and-NiFi-into-Influx-Ownlcoud/blob/master/Influxdb_DP.JPG)

- Consume MQTT topics from ThingsNetwork Server
![](https://github.com/shivupoojar/ThingsNetwork-IoT-Data_aquistion-using-MQTT-and-NiFi-into-Influx-Ownlcoud/blob/master/MQTT_Sub_ThingsNetwork.JPG)

- Insert data in to influxdb
![](https://github.com/shivupoojar/ThingsNetwork-IoT-Data_aquistion-using-MQTT-and-NiFi-into-Influx-Ownlcoud/blob/master/influxdb.JPG)

Overall flow of activities to insert a data into owncloud from ThingsNetwork Server:
- Consume MQTT topics from ThingsNetwork Server
- Read sensor data from MQTT topic(Which is in json format)
- Collect and append the data in to day wise csv file
- Finally, push csv file to owncloud @ every day 1am.

Apache Nifi pipeline for the above mentioned flow of activities:
- Collect and append the data in to day wise csv file
![](https://github.com/shivupoojar/ThingsNetwork-IoT-Data_aquistion-using-MQTT-and-NiFi-into-Influx-Ownlcoud/blob/master/MQTTSub_AppendToCSV.JPG)

- Insert csv file to owncloud @ every day 1am.
![](https://github.com/shivupoojar/ThingsNetwork-IoT-Data_aquistion-using-MQTT-and-NiFi-into-Influx-Ownlcoud/blob/master/UploadFileToOwncloud.JPG )

