Barometer is using MS5611 for superior accuracy compared to common sensors (BMP280...)

### Technical summary
Interface: I²C  
Voltage range: 1.8-3.6V  
Total Error Band, no autozero, at 25°C, 700..1100 mbar: **±1.5mBar**  

### Important information  
:bangbang: Note the sensor give the absolute pressure measurement a your location.  
Usual pressure used for weather information is normalized at sea level.  
Then, the measurement has to be compensated with altitude to be used for weather information.  

A simple formula is to add 1mbar / 8.36meter then barometer(mbar) = pressure(mbar) + altitude(meter) / 8.36(mbar) 

A simple python script is available here https://github.com/bonjour81/ESP8266-MQTT-WEEWX/blob/master/MS5611-MQTT-WEEWX  

This script can be added in crontab for regular measurement.
example:
set the script as executable  
`chmod +x MS5611-MQTT-WEEWX`  
add this in /etc/crontab :  
`*/5 * *   *   *   your_user_name  /home/username/MS5611-MQTT-WEEWX`  
You may adapt the path to your system.  

### Links

[MS5611 on TE website](http://www.te.com/usa-en/product-CAT-BLPS0036.html)  
[MS5611 Datasheet](http://www.te.com/commerce/DocumentDelivery/DDEController?Action=showdoc&DocId=Data+Sheet%7FMS5611-01BA03%7FB%7Fpdf%7FEnglish%7FENG_DS_MS5611-01BA03_B.pdf%7FCAT-BLPS0036)

Libraries:  
https://github.com/gronat/MS5611  
https://github.com/jarzebski/Arduino-MS5611  
https://github.com/ControlEverythingCommunity/MS5611-01BXXX  