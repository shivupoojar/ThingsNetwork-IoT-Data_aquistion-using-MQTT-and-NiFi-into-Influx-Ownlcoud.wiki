**Installing Apache Nifi and Data pipelines**
This manual focuses on installing Apache Nifi using docker and constructing data pipeliens for archiving IoT sensor data from ThingsNetwork Server

**Installing Apache Nifi**
Apache nifi can installed using docker image



Overall flow of activities to insert a data into influxdb from ThingsNetwork Server:
- Consume MQTT topics from ThingsNetwork Server
- Read sensor data from MQTT topic(Which is in json format)
- Reformat the data acording to Influxdb Line protocol format
- Finally, insert data in to influxdb

Overall flow of activities to insert a data into owncloud from ThingsNetwork Server:
- Consume MQTT topics from ThingsNetwork Server
- Read sensor data from MQTT topic(Which is in json format)
- Collect and append the data in to day wise csv file
- Finally, push csv file to owncloud @ every day 1am.
