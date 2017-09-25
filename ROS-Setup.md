## How to Build the ROS Packages

###### Bjarki Sigurðsson 13.09.2017 (Updated 18.09.2017 by BS)

- Clone this repository into a local directory of your choice:

```
cd <repo-path>/ && git clone https://github.com/RMUASD-Team2-2017/UASD.git
```

- Navigate to the catkin workspace and create a symbolic link:

```
cd <path-to>/catkin_ws/src && ln -s <repo-path>/UASD/GCS <linkname>
```

- Clone mavros and branch to version 0.18.7 (224ef421df6029bd81419fc915ccdb5c607648cb):

```
git clone https://github.com/mavlink/mavros.git && cd mavros
git checkout 224ef421df6029bd81419fc915ccdb5c607648cb && cd ..
```

- Follow Geofence->­Dependencies in order to install GeographicLib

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

