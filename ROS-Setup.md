## How to Build the ROS Packages

###### Updated 25.09.17 by Bjarki

#### Dependencies

1. The pre-flight node uses a weather data API which depends on the xmltodict python package. Running the node also requires that relevant Python scripts have execute permission.
    - If you don't have pip for python package installations, run ```sudo easy_install pip```
    - To install xmltodict, run ```pip install xmltodict```
    - To give execute permission to all python scripts, run ```cd <repo-path>/GCS/src && chmod -R +x *.py```
1. The geofence requires GeographicLib.
    - The library may be downloaded [here](https://sourceforge.net/projects/geographiclib/files/distrib/GeographicLib-1.48.tar.gz/download). 
    - An installation guide is available [here](https://geographiclib.sourceforge.io/html/install.html). Make sure to use the cmake instructions. Stick to the defaults without installing the additional stuff.
1. The ROS network requires MAVROS 0.18.7.
    - Clone the MAVROS directory by running ```cd <path-to>/catkin_ws/src && git clone https://github.com/mavlink/mavros.git```
    - Checkout to branch 0.18.7 by running ```cd mavros && git checkout 224ef421df6029bd81419fc915ccdb5c607648cb```
    - Note that ros-kinetic-mavlink should be version ```2017.8.8-0xenial-20170807-233439-0800``` NOT ```2017.9.9-0xenial-20170909-081035-0800```
        - One can check the version using synaptic package manager ``` sudo synaptic```
        - Remove the wrong version with ```sudo apt-get remove ros-kinetic-mavlink```
        - Install the right one by double clicking the ```ros-kinetic-mavlink_2017.8.8-0xenial-20170807-233439-0800_amd64.deb``` file available in depends in this repository.
1. The MAVLink communication requires (at least in simulation) a specific version of the sensor_msgs package included in the depends folder on this repo's master branch. Make sure to include this in your catkin workspace and compile it before running the drone communication node (This is prompted by the mavros px4 simulation complaining about the mavros_msgs/BatteryStatus message).

#### Setup

- Clone this repository into a local directory of your choice:

```
cd <repo-path>/ && git clone https://github.com/RMUASD-Team2-2017/UASD.git
```

- Navigate to the catkin workspace and create a symbolic link:

```
cd <path-to>/catkin_ws/src && ln -s <repo-path>/UASD/GCS <linkname>
```

- Build the GCS ROS package(named gcs):
```
cd .. && catkin_make
```

- You may need to run the catkin-generated setup script before using the package:

```
source devel/setup.bash
```

- To verify that everything builds and the nodes run smoothly, run the gcs launch script:

```
roslaunch gcs ground_control_station.launch
```

