A dummy node for the docking station have been implemented.
The node provides a service for opening the docking station and a topic from which its possible to get the temperature and humidity. 

**How to use**

To open the docking station call the service: /docking_station/openDock.
The service will respond with a true or false, right now it is hardcoded as a true.

Subscribe to the topic: /docking_station/dock_data in order to get the temperature and humidity. 
The message received is a custom made message: "dockData.msg", which contains two floats with the temperature and humidity. The docking station data is published every 1sec, and is currently consisting of hard-coded values.

**Hardware**

In order to keep the drone battery fully charged a charging platform have been build.
The initial thoughts of the charging platform was to use magnetic connectors which would then automatically be disconnected when the drone took of. But instead of the magnetic connectors it was decided to make another design which is described below.

The final charging platform design consists of a ground plate with six pillars created of laser-cut wood. On four of these pillars there are mounted aluminium plates which have been bend like a "v", these connectors are wired to the battery charger. The pillars are placed so that the they fit under the drone arms. 
On the drone there is mounted connectors, which fit into the pillars "v"-connectors, and which is wired to the battery charging connector.

The drawings for the laser-cut pieces can be found in dropbox under the CAD folder.

**Raspberry Pi 3**
/etc/systemd/system/docking_station.service
sudo systemctl enable docking_station.service



