# Current state
The node is a MVP solution which only has the basic needed functionality. The database has more features that are considered nice to have at the moment and the implementation of these are thus postponed for now.

# Functionality
The web_interface_node consists of the web_interface_node.py which wraps the class web_inteface.py. 

web_interface.py uses the requests library as a REST-client to access the database on the urls specified in the wiki using basic authentication. The supported functionality is:
* get deploy requests
* set preflight data
* set uav state
* set current location
* set drone id and eta (for a given AED request)
* set mission completed

The functionality is exposed to the gcs system as topics from web_interface_node.py as described below.
## Deploy request (Published)
Deploy requests are pulled at a rate of 1 Hz at the get_requests_url. Whenever a requests is received, the position is pulled from get_specific_request_single_url and published onto the topic **/web_interface/deploy_request**. The web_interface is also set into the _active_ state in which it will not received any new requests but only update position of the current requests. Any updates in position is not currently published on the topic.

## Set preflight data (Subscription)
Pre flight data is any information which may be relevant when a mission is initialized.

Pre flight data is set using the topic **/web_interface/listen/set_preflight_data**.

The message is of type setPreflightData.msg which includes:
* **waypoint** cur_position:  The current position (at the gcs)
* **waypoint** target_position: Position of the request
* **path** path_waypoints : The path returned by the path planner
* **std_msgs/String** weather: A string describing the weather (just for documentation)
* **float32** wind: The wind reported by the preflight check.
* **float32** humidity: The hmiditye reported by the preflight check.
* **float32** temperature: The temperature reported by the preflight check.

NOTE: At the moment path is used to generate cur_position and target_position in the webinterface node. Wind, humidity and temperature are likewise used to generate the weather string. cur_position, target_position, and weather may thus be empty in the message.

## Set UAV state
The UAV state refers to the terms adapted from Falck (and expanded to fit the task) to describe the state of an operation as described in the database wiki. Note that the database will reject a wrong state!

UAV state is set using the topic **/web_interface/listen/set_uav_state**.

The message is of type std_msgs/String where one should remember to access the string as msg_name.data.

## Set current location
This functionality is used to continuously update the posistion of the drone, to make it visible to the requester.

The location is set by having the set web_interface_node subcribe to topic **/drone_communication/globalPosition** published by the drone_communication node.

The message type is sensor_msgs/NavSatFix which includes several fields. In this case we are only interested in
* **float64** latitude
* **float64** longitude

## Set drone id and eta
This service is used to set the drone assigned for a mission and its expected time of arrival (eta).

This functionality is only available locally in the web_interface.py class as a function which takes a drone_id and an estimated time of arrival as parameters.

## Set mission completed
This is used to signal to the database that the drone has arrived at the target destination and thus completed its mission.

Mission completed is set using the topic **web_interface/listen/mission_done**.

The message type is std_msgs/Bool where the value is currently unused.

# Dependencies
Install requests for python:
```
pip install requests
```