Temperature, Humidity & Rain will be handled by a single ESP8266, supply by Li-ion battery & Solar panel

### Architecture
![TH rain bloc diagram](http://www.meteosaintsulpice.fr/mqtt/TH_rain_sensor.svg)


### ESP8266

A Wemos D1 mini pro will be used as ESP8266 wifi.
I will periodically get T&H values from HDC1010 and read the count of tipping bucket from PCF8583.

### PCF8583

This is a RTC IC from NXP.  
It can be used as a counter by removing the crystal and use crystal pin as counter input.  
Arduino library exists to read and clear the counter.  

### HDC1010.

HDC1010 is a high accuracy T & H sensor from TI. It is similar to HDC1080 except dust protection has been improved.  