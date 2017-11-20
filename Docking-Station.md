A node for the docking station have been implemented.
The node provides a service for opening the docking station and a topic from which its possible to get the temperature and humidity. 

**Using the docking station node**

To open the docking station call the service: /docking_station/openDock.
The service will respond with a true or false, right now it is hardcoded as a true.

Subscribe to the topic: /docking_station/dock_data in order to get the temperature and humidity. 
The message received is a custom made message: "dockData.msg", which contains two floats with the temperature and humidity. The docking station data is published every 1sec, and is currently consisting of hard-coded values.

**Using the docking station node from the RPI**

A docking station node have been made for the raspberry pi, which provides the actual temperature and humidity.
To use this node instead of the dummy node do the following.
* Connect the PI and the computer with a ethernet cable and power on the PI.
* Run the script: `"dropbox-folder"/UASD_share/Scripts/RaspberryPi.sh` to setup a static ip on the computer.
* You can now start a roscore and run the other nodes on the computer as usual. The docking station node on the raspberry pi will automatically connect when a ros master is present.


**Docking station hardware**

In order to keep the drone battery fully charged a charging platform have been build.
The initial thoughts of the charging platform was to use magnetic connectors which would then automatically be disconnected when the drone took of. But instead of the magnetic connectors it was decided to make another design which is described below.

The final charging platform design consists of a ground plate with six pillars created of laser-cut wood. On each of these pillars there are mounted aluminium plates which have been bend like a "v", these connectors are wired to the battery charger. The pillars are placed so that the they fit under the drone arms. 
On the drone there is mounted connectors, which fit into the pillars "v"-connectors, and which is wired to the battery charging connectors.

The drawings for the laser-cut pieces can be found in dropbox under the CAD folder.

**Setup software on a new Raspberry Pi 3**

Download a image with Ubuntu and preinstalled ROS from: http://www.german-robot.com/2016/05/26/raspberry-pi-sd-card-image/ 

Install the image on the memory card by using the following command (IMPORTANT! please remember that /dev/mmcblk0 should refer to the memory card):
`sudo dd bs=4M if=2017-03\ Ubuntu\ Mate\ 16.04\ +\ ROS\ Kinetic.img of=/dev/mmcblk0 status=progress`

Setup a static ip-address on the PI by inserting the following lines into /etc/network/interfaces
```
auto enxb827eb9775f2
iface enxb827eb9775f2 inet static
address 192.168.1.11
netmask 255.255.255.0
gateway 192.168.1.2
dns-nameservers 8.8.8.8
```
Connect the PI to the computer using a ethernet cable and run the following script to setup a static-ip on the computer: `"dropbox-folder"/UASD_share/Scripts/RaspberryPi.sh`

SSH into the PI: `ssh pi@192.168.1.11`

Install the DHT sensor (temperature and humidity) library as follows:
```
git clone https://github.com/adafruit/Adafruit_Python_DHT.git 
cd Adafruit_Python_DHT 
sudo python setup.py install 
```
Clone our UASD repository and checkout the "raspberry_pi" branch as follows:
```
cd /home/pi/catkin_ws/src
git clone https://github.com/RMUASD-Team2-2017/UASD.git
git checkout raspberry_pi
cd ..
catkin_make
```
Launch ROS-nodes automatically when the Raspberry Pi is powered on as follows.
First create a service file: /etc/systemd/system/docking_station.service with the content from below.
Then enable the service by `sudo systemctl enable docking_station.service`
```
[Unit]
Description=Launch docking-station-node service

[Service]
Type=simple
ExecStart=/home/pi/catkin_ws/src/UASD/scripts/start_docking_station.sh  
Restart=always
RestartSec=5
WorkingDirectory=/home/pi/catkin_ws/src/UASD/
User=root
Group=root

[Install]
WantedBy=multi-user.target
```
Everything should now be up and running, and the raspberry pi is ready to use.