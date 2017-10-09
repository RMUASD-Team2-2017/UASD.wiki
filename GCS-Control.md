# GCS Control
This node oversees all the different elements of the ground control station. It is implemented in the form of a state machine, described in the table below. Each state in the table is followed by the next one below it.

State | Procedure
--- | ---
IDLE | <ul><li> Monitor docking station temperature and humidity (topic `docking_station/dock_data`)</li><li>(Eventually,) receive distress call from database (topic `web_interface/deploy_request`)</li></ul>
RECEIVED_DISTRESS_CALL | <ul><li> Start path planning (service `path_planner/plan`)</li><li> Start pre-flight check (service `pre_flight_node/preFlight`)</li></ul>
PREPARE | <ul><li>Upload mission (service `drone_communication/uploadMission`)</li><li>If pre-flight check is successful, open docking station (service `docking_station/openDock`)</li></ul>
WAIT_FOR_READY | <ul><li>Wait while docking station opens (service `docking_station/openDock`)</li></ul>
DEPLOY | <ul><li>Arm the drone (service `drone_communication/arm`)</li><li>Take off (service `drone_communication/startMission`)</li></ul>
FLYING | <ul><li>Wait for the drone to finish the mission (topic `drone_communication/missionState`)</li></ul>
ARRIVED | <ul><li>AED was delivered successfully!</li></ul>