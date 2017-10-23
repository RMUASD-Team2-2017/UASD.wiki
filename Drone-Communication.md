# Current state
A simple basic node has been setup. The node is basically a wrapper for the mavros node and is also intented to wrap the future GSM node.

The maximal distance between waypoints is 900m. This must be handled externally (by the path planner).

# Functionality
The node provides a number of services that may be accessed using /drone_communication/:
* uploadMission: Uploads a series of waypoints
* clearMission: Clears the onboard mission list
* arm: Arms the drone
* disarm: Disarms the drone
* takeoff: Take off to a predefined height at current location
* land: Lands at current location

# Usage
1. Call the service /drone_communication/uploadMission with a list of waypoints of type gcs/waypoint.h. The waypoints has a lat, lon, alt, and type field. The type field may have values 0 (takeoff), 1 (waypoint), and 2 (land).
2. Call /drone_communication/arm to start the mission.

# How it works
The uploadMission service 
* clears eventual onboard mission waypoints
* disables datalink loss failsafe (by setting parameter NAV_DLL_ACT value to 0), as it prevents mission operation in simulation
* sets the mode to AUTO-MISSION
* uploads the waypoints

The arm service arms the drone which immediately starts a mission if in mission mode or another behavior based on the mode.

# Improvement attempt
The mavros seems to be rather unstable, as it returns success on service calls even when they are not successfull. An attempt to improve the drone_communication node uses a state machine. To use this of the functionality described above:
1. Change the callback in mission_upload_service_client from missionUploadServiceCallback to missionUploadServiceCallback2.
2. Uncomment dc.control() in main
3. In gcs_control_node deploy state machine case: Uncomment start_msg and comment out arm_msg.
4. Build and run the system as usual by initiation a mission using the webinterface/request_deploy topic.  

# Todo
* Implement functionality to stop/pause an ongoing mission: Might simply be to change mode

# Pixhawk Parameters
In case other parameters need to be changed a fill list is found here: https://dev.px4.io/en/advanced/parameter_reference.html

# Timesync error in mavros GCS
If it is experienced that the mavros GCS continually sends timesync messages to the PixHawk FC it is a problem between the translation of time formats and can be fixed by disabling the time synchronization between the mavros GCS and the PixHawk FC. To disable the time synchronzation change **~conn/timesync** to **0.0** in **px4_config.yaml** (find using: ´´find -iname "px4_config.yaml"´´)