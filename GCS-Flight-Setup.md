###### Updated 04.12.2017 by Bjarki

**As of 04.12.2017, The pre-flight node requires that the gsm_listener.py node (GCS) is receiving dummy data from the GsmHandler.py script (OES)**

To quickly start the simulation in three terminals(One for gazebo/mavros, one for gcs_control and one for remaining gcs nodes), use the shell script (after correcting absolute paths)
```
UASD_share/Scripts/simulation_bjarki.sh
```

Old way below.

If running in simulation, in two terminals, run the following two commands:
```
cd <path-to-px4-firmware>/Firmware && make posix_sitl_default gazebo
```
```
roslaunch mavros px4.launch fcu_url:="udp://:14540@127.0.0.1:14557"
```

For a clean mavros version without px4 additions, run (contents of uasd.launch specified in mavros section):
```
roslaunch gcs mavros_uasd_drone.launch # Real drone
roslaunch gcs mavros_uasd_simulation.launch # Simulation
```

In order to start all the ROS nodes silently, run the command:
```
roslaunch gcs ground_control_station.launch
```
In order to start all the ROS nodes silently in the background while listening to the gcs_control_node, run:
```
nohup rosrun gcs docking_station_node &
nohup rosrun gcs path_planner_node &
nohup rosrun gcs web_interface_node.py &
nohup rosrun gcs pre_flight_node.py &
nohup rosrun gcs drone_communication_node &
rosrun gcs gcs_control_node
```

In order to listen to debug messages from the nodes, remove the nohup command from the above command. Remember to kill the background processes (using e.g. ```kill $(jobs -p)```) when you want to start the test over.

With the gcs_control_node in idle state and all other nodes running, approve a request on the server to send the drone off to the corresponding coordinates.