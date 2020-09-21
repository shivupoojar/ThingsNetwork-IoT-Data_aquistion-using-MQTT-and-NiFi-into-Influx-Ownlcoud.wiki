Setting up application and device in ThingsNetwork\

- Create an account in ThingsNetwork(https://www.thethingsnetwork.org/)
- Create an application in ThingsNetwork(https://www.thethingsnetwork.org/docs/applications/add.html)
- Register device in to an application(https://www.thethingsnetwork.org/docs/devices/registration.html)

Simulating devcie and decoding the payload in ThingsNetwork:

Instead of using real devices and LORAWAN gateway, We will simulate the device to send some sample payload and decode it when data is recieved in thingsnetwork application.\
Now in the section **Simulate Uplink**, add Hexadecimal payload of your own size(Ex. AA FF AA FF AA CC DD AA FA CA 12 bytes),\ 

![](https://github.com/shivupoojar/ThingsNetwork-IoT-Data_aquistion-using-MQTT-and-NiFi-into-Influx-Ownlcoud/blob/master/Payload_added.JPG)

Decode the payload:
Decoding is the process to convert hexa decimal payload in to json data consisting of different parameter values sent by the sensor and it's associated metadata.
In the below figure, the payload is decoded as:
```
function Decoder(bytes, port) {
  var decoded = {};

  var cInt = (bytes[0] << 8) | bytes[1]; // temperature ºC
  var rem =(bytes[2] << 8) | bytes[3]; // humidity %
  var pre = (bytes[4]) + // pressure is a 4-byte value
  ((bytes[5]) << 8) 
      + ((bytes[6]) << 16) 
  + ((bytes[7]) << 24) ;
  var alt = (bytes[8] << 8) + bytes[9];
  
  

  // Decode integer to float
  decoded.temp_c = cInt / 100;
  decoded.humidity = rem / 100;
  decoded.pressure = pre / 100;
  decoded.altitude = alt / 100;

  return decoded;
}
```
![](https://github.com/shivupoojar/ThingsNetwork-IoT-Data_aquistion-using-MQTT-and-NiFi-into-Influx-Ownlcoud/blob/master/decode.JPG)


