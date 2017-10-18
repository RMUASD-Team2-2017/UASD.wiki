The Onboard Embedded System is a python program consisting of a number of modules primarily run in threads. Their main objective is to ensure a safe flight by monitoring the redundant gps and telemetry systems, and eventually command the drone to take appropriate action.

# OES.py
This is the main script which runs all other modules. The dronekit may be run in this thread/scope, as it is not run in a seperate thread.

This module is responsible of starting and stopping all other threads, and in some cases provide communication between threads though this is sought to be minimal.

Communication structures:
* 

# DroneHandler.py

# GsmHandler.py

# ConnectionMonitor.py

# GpsModule.py

# GpsMonitor.py

# OnboardControl.py