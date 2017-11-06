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
2. Call drone_communication/startMission to start the mission.

# Interventions services:
* /drone_communication/loiter: Loiters at current position.
* /drone_communication/continueMission: Resumes mission after loiter was called.
* /drone_communication/returnToLaunch: Returns to launch with built in RTL.
* /drone_communication/land: Lands at current position.
* /drone_communication/disarm: Terminates by in-air disarm.

The services must be called consecutively, until the return true and success. This may be achived by simply calling them in ENROUTE as the state changes to the INTERVENTION-states when the intervation is actually performed through mavros.

# How it works
* statemachine in control():
   * WAIT_FOR_CONNECTION: Waits for drone connection
   * SETUP:
      * NOTE: The setup cannot continue until the mode is switched to anything but manual on the rc.
      * Clears eventual onboard mission waypoints 
      * disables datalink loss failsafe (by setting parameter NAV_DLL_ACT value to 0), as it prevents mission operation in simulation
      * sets the mode to AUTO.MISSION
      * Each of these procedures are attempted 10 times before an error is reported
   * IDLE: Wait here until a mission is uploaded with uploadMission service.
   * WAIT_FOR_DEPLOY: Wait here until the mission is started with startMission service.
   * ARM: Arms the drone in 10 attempts or reports error
   * ENROUTE: This is the state when flying.
   * ARRIVED: The drone gets here when it has arrived. This is determined by a callback on the /mavros1/missionlist.
   * INTERVENTION_LOITER, INTERVENTION_RTL, INTERVENTION_LAND_HERE, INTERVENTION_TERMINATE: We are here when we have intervented the mission.
      * We can escape from INTERVENTION_LOITER by calling the /drone_communication/continueMission service.
   * ERROR_STATE: The state we jump to on errors. We cannot escape from here again.
* uploadMission service: Uploads the waypoints 


The startMission service arms the drone which immediately starts a mission if in mission mode or another behavior based on the mode.

# Old version
The mavros seems to be rather unstable, as it returns success on service calls even when they are not successfull. The old version without state machine control may be used like this:
1. Change the callback in mission_upload_service_client from missionUploadServiceCallback2 to missionUploadServiceCallback.
2. Comment out dc.control() in main
3. In gcs_control_node deploy state machine case: Comment out arm_msg and uncomment out arm_msg.
4. Build and run the system as usual by initiation a mission using the webinterface/request_deploy topic.  

# Pixhawk Parameters
In case other parameters need to be changed a fill list is found here: https://dev.px4.io/en/advanced/parameter_reference.html

# Timesync error in mavros GCS
If it is experienced that the mavros GCS continually sends timesync messages to the PixHawk FC it is a problem between the translation of time formats and can be fixed by disabling the time synchronization between the mavros GCS and the PixHawk FC. To disable the time synchronzation change **~conn/timesync** to **0.0** in **px4_config.yaml** (find using: `find -iname "px4_config.yaml"`)