Installing Indluxdb and Grafana

Influxdb(https://www.influxdata.com/):
Influxdb is a time series database and it can be used to store the IoT Senssor data base on it's arrival timestamp.

It can be installed using docker container image[(Docker hub link for the image)](https://hub.docker.com/_/influxdb)
```
docker run -p 8086:8086 --name influx -v influxdb:/var/lib/influxdb influxdb

```
