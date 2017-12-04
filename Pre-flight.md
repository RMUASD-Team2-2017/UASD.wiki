# Pre-flight node
##### Updated 04.12.2017 by bjarkips
The pre-flight node is implemented in ```GCS/src/pre_flight_node.py```. It collects weather data from the requested delivery location (topic ```/drone_communication/globalPosition```) using the yr.no API described below.

The node provides a single service named ```pre_flight_node/preFlight```. This service updates the weather data, performs some basic checks for extreme temperatures or wind speed and returns a boolean stating whether take-off is permitted or not. The weather data (temperature, humidity, wind speed) is also returned by the service.

The node also checks the battery level: Both the one indicated by the drone through MAVLink (topic ```/drone_communication/batteryStatus```) and also the individual cell voltages monitored by the docking station (topic ```/docking_station/dock_data```). The current lower threshold on this voltage is 3.7V. This is may be quite low but has been selected since, during testing, the battery voltage should be checked by the team before flight.

The node also checks the GSM connection to the OES. It will allow flight only if the gsm_listener.py node has received data indicating that the ```connectionState``` and ```gpsState``` are both OK (As of 04.12.2017, this only checks that the the states match the dummy values set on the OES). 

This service is called by the ```gcs_control_node``` which updates its state (from ```PREPARE``` to ```WAIT_FOR_READY```) after a successful check. The ```gcs_control_node``` also has attributes in which it stores the weather data.

# Weather Data

### Module description
The python class weather.py is able to grab weather data, for a given location, from [www.yr.no](www.yr.no).
The weather data are for the next 9 days, so the module sorts and grabs the data which is closest to the current time, with a resolution of 1 hour.

To use the module do the following:
* Create a object of the weather class
* Use the method setLocation(latitude, longitude, MSL) 
* Use the methods getTemperature, getWindDirection, getWindSpeed, getWindCategory, getHumidity

It is possible to get more weather information easily, if it makes sense (talk to Jørgensen).

### Yr API 
The module uses the yr API, which is described here: [http://api.met.no/weatherapi/locationforecastlts/1.3/documentation](http://api.met.no/weatherapi/locationforecastlts/1.3/documentation).





