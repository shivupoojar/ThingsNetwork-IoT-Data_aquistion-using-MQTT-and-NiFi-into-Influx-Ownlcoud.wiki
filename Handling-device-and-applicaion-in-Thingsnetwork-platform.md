Setting up application and device in ThingsNetwork\

- Create an account in ThingsNetwork(https://www.thethingsnetwork.org/)
- Create an application in ThingsNetwork(https://www.thethingsnetwork.org/docs/applications/add.html)
- Register device in to an application(https://www.thethingsnetwork.org/docs/devices/registration.html)

Simulating devcie and decoding the payload in ThingsNetwork:

Instead of using real devices and LORAWAN gateway, We will simulate the device to send some sample payload and decode it when data is recieved in thingsnetwork application.\
Now in the section **Simulate Uplink**, add Hexadecimal payload of your own size(Ex. AA FF AA FF AA CC DD AA FA CA 12 bytes),\ 

![](https://github.com/shivupoojar/ThingsNetwork-IoT-Data_aquistion-using-MQTT-and-NiFi-into-Influx-Ownlcoud/blob/master/Payload_added.JPG)

Decode the payload:
![](https://github.com/shivupoojar/ThingsNetwork-IoT-Data_aquistion-using-MQTT-and-NiFi-into-Influx-Ownlcoud/blob/master/decode.JPG)


