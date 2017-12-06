The Onboard Embedded System is a python program consisting of a number of modules primarily run in threads. Their main objective is to ensure a safe flight by monitoring the redundant gps and telemetry systems, and eventually command the drone to take appropriate action.

Logging is handled using the logging module to output everything structured in one terminal. Print statements are avoided whenever possible. Any new modules should specify `logger = logging.getLogger(__name__)` right after the imports.

# Configuration
Configuration of connection strings for devices, baudrates and the like are loaded from the file `config.cfg` which should be placed in the same directory as `OES.py`.

The format is:
```
[drone_connection]
fc_connection_string: 127.0.0.1:14540
fc_connection_baud: 921600
sniff_connection: /dev/ttyUSB0
sniff_baud: 57600
gps_string: /dev/ttyACM0
gps_baud: 9600
geofence_file: /home/mathias/Dropbox/ROBTEK/9.-semester/RMUASD/UASD_share/geofence/geofence.txt
pika_connection_string = amqp://wollgvkx:6NgqFYICcYPdN08nHpQMktCoNS2yf2Z7@lark.rmq.cloudamqp.com/wollgvkx
```

# OES.py
This is the main script which runs all other modules. The dronekit may be run in this thread/scope, as it is not run in a seperate thread.

This module is responsible of starting and stopping all other threads, and in some cases provide communication between threads though this is sought to be minimal. The rather peculiar while loop ensures keyboard interrupts are handled properly. It should probably be expanded to also handled other interrupt signals, like kill.

## Thread control
All threads run in a while loop based and are controlled using their parent class StoppableThread. StoppableThread is inspired by different resources online (which I cannot find anymore). The thread is started with threadName.start() which invokes a run method which overrides the standard run method. The thread may be stopped using threadName.stop() which exits the while-loop in the run method (see one of the modules for an example). All cleanup must be performed after the while loop in the run method.

## Communication structures 
* drone_handler_signal_queue: Holds signal from the DroneHandler. Use of a function is not possible, as the handler must be instantiated before OnboardCotrol because OnboardControl depends on it.
* command_queue: Holds commands from GsmReceiver to OnboardControl
* gsm_transmit_queue: Holds messages to be transmitted by GsmTalker

# DroneHandler.py
The DroneHandler creates and maintains a connection to the flight controller using dronekit. There are no threads in this class, as it is run in the main thread where its methods are accessible by other threads. A dronekit vehicle object is instantiated in the constructor and used for all control. Every access to methods and attributes are protected by a `threading.Lock()` as dronekit is reported not threadsafe.

The provided functionality is:
* Terminate flight: Disarm, even in-air. This might be expanded with descending to a low altitude first for safety reasons.
* Return to launch: Use the built-in flight controller return to launch feature. Make sure it is configured properly.
* Land at current location: Use the built-in flight controller land feature. Make sure it is configured properly.
* Loiter: Use built in flight controller feature to stay at current location.
* Resume mission: Set flight controller to mission mode.

There are two implementations in dronekit and pymavlink respectively. Dronekit was the initial implementation but it failed to maintain link with the drone and was thus substituted by pymavlink. 

A completion state of the mission is determined based on the mode of the drone and the current waypoint and available through `get_state()`. The states are:
* Idle: Before the drone is armed.
* Takeoff: The drone is ascending.
* Enroute: The drone flies toward the destination.
* Landing: The drone is descending.
* Landed: The drone is disarmed and safe to approach.

Furthermore the position and mode is stored in a attributes accessible by the `get_position()` and `get_mode()` methods, and every heartbeat is signaled using a queue. The home position is also stored to get a zero height and obtainable through `get_home_position()`. It is stored when the drone is in manual mode, no position has yet been stored (`self.home_position is None`) and at least 3D gps fix has been obtained. In the dronekit based implementation some actions require use of decorator functions which obtains access to the class using a peculiar hack developed by group 1.
 
# GsmHandler.py
The GsmHandler holds a GsmReceiver and a GsmTalker class. 

The receiver receives messages on the /toDrone topic and adds them to the gsm_command_queue which is  consumed by OnboardControl that may e.g. abort the mission. For supported commands see OnboardControl below. The time of heartbeat messages are marked and may be accessed with the `get_heartbeat()` method which is appropriately locked.

The talker transmits messages from the gsm_transmit_queue to the /toGcs topic whenever a message is available. 

The topics may be changed using the `topic` argument.

The queues are on purpose non-persistent as we don't want to receive old messages. And may be changed by making the queues durable and changing `delivery_mode` to 2.

Both the talker and listener has been modified to support loss of connectivity.

# ConnectionMonitor.py
The ConnectionMonitor is responsible of monitoring the state of the communication lines. It is prepared to monitor gsm, sniffing mavlink to and from the drone, and the serial connection to telemetry port 2 of the flight controller. At the moment it only monitors gsm and sniffing from the ground, as the GCS is responsible of monitoring the connection from the drone, and serial connection is not expected to fail. The serial connection monitoring may be implemented as a simple override that reports master failure as the OES will not be able to control anything, if this is broken.

The monitor reports 9 states ranging from STATE_CON_OK = 'STATE_CON_OK' to failure of both telemetry (to Drone sniffing) and GSM in steps of `OK`, `TIMEOUT`, and `LOST`. A tenth state `STATE_CON_NOT_YET = 'STATE_NO_CON_YET'` reports that no heartbeat has been received yet.

It must be provided functions to retrieve heartbeats of the desired links as arguments.

## MavlinkListener
This module also includes a simple listener which listens for heartbeats in mavlink connections. The time of heartbeats are stored and accessible with the `get_heartbeat()` method.

# GpsModule.py
The GpsModule is a hardware driver responsible of receiving data from the external gps and making it available to the OES. The information is read from a serial interfae where the nmea GGA and GSA messages respectively provides position and DOP information. This information is available via the `get_position()` method with appropriate locking.

# GpsMonitor.py
The GpsMonitor is responsible for monitoring the state of the "internal" gps in the flight controller and the external gps connected to the OES. The comparison is performed much like in the ConnectionMonitor, however only the worst of the two states are reported. The states are 'STATE_OK', 'STATE_TIMEOUT' (loss in an accepted amount of time), and 'STATE_LOST' (loss above accepted time). The monitor is prepared to report whether one or both gps signals are lost but this is not yet implemented.

If the state is not 'STATE_TIMEOUT' or 'STATE_LOST' the distance between the positions are further calculated. If the distance is below a threshold 'STATE_OK' is reported otherwise 'STATE_MISMATCH' is reported.

All states are reported using the signal_function attribute which is in fact a function from the OnboardControl module.

If a geofence is loaded by passing the argument `geofencefile=somepath` the point is checked for inclusion in the 2D geofence polygon. The check is only performed if all other checks are okay. If the point is within in the geofence `STATE_OK` is signalled, if not the signal is `STATE_GEOFENCE_BREACH`. The geofence is expanded to a simple 3D version which uses a relative altitude by subtracting the home_position altitude from the absolute altitude to test that the drone flies below the `maxHeight`. The `maxHeight` defaults to 100 m as restricted by danish legislation. The geofence is based on the point-in-polygon method and the algorithm is copied from here: http://www.dgp.toronto.edu/~mac/e-stuff/point_in_polygon.py (more copyright information in function description in comment block). The geofence operates in UTM and converts all points to UTM. The test point must be converted to UTM before testing.

# WebInterface.py
The WebInterface is responsible of retrieving abort signals given in the GUI. It polls the `stop_drone` api interface at 1 Hz and forwards the signal to the OnboardControl thread by putting them in the command_queue.

# OnboardControl.py
The OnboardControl is the central element which receives all signals and takes actions when required. The signals are received using methods, provided to other modules, which updates attributes of the OnboardControl class with appropriate locking. Gsm commands are received through the gsm_command_queue. 

The control is performed in a loop that runs at a standard rate of 2 Hz which may be customized using the rate argument. The control checks whether one of the attributes, representing the state of the other modules, is within one of the action lists. The implementation simply checks the action lists with decreasing priority. All states which requires actions must this be placed in the appropriate action list while all others should be placed in the no action list.

The action lists are (listed with decreasing priority):
* Terminate flight
* Land here
* Return to launch
* Wait here

The gsm commands sets flags which are checked along with the actions queues. At the moment we support these gsm commands:
* Terminate flight (json type ACTION_TERMINATE)
* Land here (json type ACTION_LAND_HERE)
* Return to launch (json type ACTION_RETURN_TO_LAUNCH)

The only action which may be recovered is "wait here" and this is thus also the only action which may be invoked more than once. This is implemented as a timer that clears the `wait_here_activated` boolean that blocks for another invocation of the action after a desired time. This also reenables the mission mode on the fc. NOTE: REENABLING MISSION IS NOT TESTED YET. All actions may be overridden by an action with a higher priority. The actions are executed as a call to the appropriate function in the DroneHandler.

The OnboardControl is only active when the drone is not in `MANUAL` mode to ensure that manual override is always possible.

# Requirements
The following requirements may be installed with pip install - it may require sudo.
## Should be standard
* threading
* time
* logging
* Queue
* sys
* math
* json
* os
* ConfigParser

## Custom packages
* pika=0.11.0
* utm=0.4.2
* dronekit=2.9.1
* pymavlink=2.2.5
* requests=2.18.4
* pynmea2=1.10.0
* pyserial=3.4
* shapely=1.6.2.post1
