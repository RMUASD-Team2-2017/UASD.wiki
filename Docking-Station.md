A dummy node for the docking station have been implemented.
The node provides a service for opening the docking station and a topic from which its possible to get the temperature and humidity. 

**How to use**

To open the docking station call the service: /docking_station/openDock.
The service will respond with a true or false, right now it is hardcoded as a true.

Subscribe to the topic: /docking_station/dock_data in order to get the temperature and humidity. 
The message received is a custom made message: "dockData.msg", which contains two floats with the temperature and humidity. The docking station data is published every 1sec, and is currently consisting of hard-coded values.

**Hardware**

In order to keep the drone battery fully charged a charging platform have been build.

