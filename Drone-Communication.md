# Current state
A simple basic node has been setup. The node is basically a wrapper for the mavros node and is also intented to wrap the future GSM node.

# Functionality
The node provides a number of services that may be accessed using /drone_communication/:
* uploadMission: Uploads a series of waypoints
* clearMission: Clears the onboard mission list
* arm: Arms the drone
* disarm: Disarms the drone
* takeoff: Take off to a predefined height at current location
* land: Lands at current location

# Usage
1. Call the service /drone_communication/uploadMission with a list of waypoints of type gcs/waypoint.h. The waypoints has an lat, lon, alt, and type field. The type field may have values 0 (takeoff), 1 (waypoint), and 2 (land).
2. Call /drone_communication/arm to start the mission.

# How it works
The uploadMission service 
* clears eventual onboard mission waypoints
* disables datalink loss failsafe (by setting parameter NAV_DLL_ACT value to 0), as it prevents mission operation in simulation
* sets the mode to AUTO-MISSION
* uploads the waypoints

The arm service arms the drone which immediately starts a mission if in mission mode or another behavior based on the mode.


# Todo
* Implement functionality to stop/pause an ongoing mission: Might simply be to change mode

# Pixhawk Parameters
In case other parameters need to be changed a fill list is found here: https://dev.px4.io/en/advanced/parameter_reference.html