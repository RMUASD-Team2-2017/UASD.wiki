For simplicity  we use MAVROS to communicate between the GCS and the PX4.

MAVROS has a launch file for the PX4, namely px4.launch, which adds plugins and configurations fitted for the PX4 to MAVROS. This additional functionality makes MAVROS retrieve a full parameter list, the current mission list, and perhaps other parameters from the PX4. This is undesired as it is a long process over telemetry.

The uasd.launch given below is a stripped down MAVROS launch file provided by our supervisor that only starts MAVROS. No parameters, missions, or other stuff are thus transmitted providing a faster startup.

# mavros_uasd_drone.launch
```
<launch>
    <node pkg="mavros" type="mavros_node" name="mavros" clear_params="true" respawn="true">
	    <param name="fcu_url" value="/dev/ttyUSB0:57600" /> # Drone
            <param name="gcs_url" value="" />
            <param name="target_system_id" value="1" />
            <param name="target_component_id" value="1" />
    </node>
</launch>
```

# mavros_uasd_simulation.launch
```
<launch>
    <node pkg="mavros" type="mavros_node" name="mavros" clear_params="true" respawn="true">
            <param name="fcu_url" value="udp://:14540@127.0.0.1:14557" /> # Simulation
            <param name="gcs_url" value="" />
            <param name="target_system_id" value="1" />
            <param name="target_component_id" value="1" />
    </node>
</launch>
```