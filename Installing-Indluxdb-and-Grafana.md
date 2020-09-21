**Installing Indluxdb**

Influxdb(https://www.influxdata.com/) is a time series database and it can be used to store the IoT Senssor data base on it's arrival timestamp.

It can be installed using docker image[(Docker hub link for the image)](https://hub.docker.com/_/influxdb)
```
docker run -p 8086:8086 --name influx -v influxdb:/var/lib/influxdb influxdb
```
Log in to influxdb container and create database:
```
docker exec -it influx /bin/bash
```
Ue influx client to create the database:
```
$influx
>SHOW DATABASES
>CREATE DATABASE IOT
```
**Installing grafana**

Grafana is the open source analytics & monitoring solution for every database(https://grafana.com/). In this project we will use grafana for visualization of IoT sensor data stored in influxdb database.

It can be installed using docker image[(Docker hub link for the image)](https://hub.docker.com/r/grafana/grafana/)
```
docker run -d --name=grafana --restart unless-stopped -p 3000:3000 grafana/grafana
```
It can be accessed on the web using http://HOST-IP:3000 and enter Username: admin ,Password: admin

**Integrating the influxdb and Grafana**

Refer the below manual from Grafana labs to add influxdb data source and configure your queries.
https://grafana.com/docs/grafana/latest/features/datasources/influxdb/
