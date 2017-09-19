To use messages and services a few steps must be performed

**Package.xml**
* Add message_generation dependencies:
```
    <build_depend>message_generation</build_depend>  
    <run_depend>message_generation</run_depend>  
```
* Add build and runtime dependencies for any dependent packages, e.g. std_msgs.

**Package CMakeLists.txt**
* Add message_generation as a dependency in find_package()
* For messages: Uncomment add_message_files and add the messages, e.g.:  
```
    add_message_files(  
      FILES  
      path.msg  
      waypoint.msg  
    )  
```
* For services: Uncomment add_service_files and add the services, e.g.:  
```
    add_service_files(  
      FILES  
      planPath.srv  
    )  
```
* Generate the messages and services by uncommenting generate_messages. Also remember to add dependencies (other packages) e.g.:  
```
    generate_messages(  
      DEPENDENCIES  
      std_msgs  
    )  
```
* Add message dependency to executables (the nodes), e.g.:  
```
    add_dependencies(path_planner_node ${${PROJECT_NAME}_EXPORTED_TARGETS} ${catkin_EXPORTED_TARGETS} gcs_generate_messages_cpp)  
```

**In .cpp or .h files**  
Always remember to include the relevant message and service messages. Remember the are .h files not .msg or .srv, e.g.:
```
    #include "gcs/planPath.h"
    #include "gcs/waypoint.h"
    #include "gcs/path.h"
```
**Publishing to topics**
```
    ros::Publisher pathPublisher; // In a class: Put this in .h
    pathPublisher = nh.advertise<gcs::path>("/path_planner/path",1); // In a class: Put this in the constructor
```
**Providing a service**
```
    ros::ServiceServer planPathService; // In a class: Put this in .h
    bool callbackPlanPathService(gcs::planPath::Request &req, gcs::planPath::Response &res); // In a class: Put this in the constructor

    // The callback is called whenever the service is called from another node, e.g.:
    bool PATH_PLANNER_CLASS::callbackPlanPathService(gcs::planPath::Request &req, gcs::planPath::Response &res)
    {
	if(isPlanning)
	{
		res.result = 1; // Access the result
	}
	else
	{
		origin = req.origin; // Access the request
		goal = req.goal;
		isPlanning = true;
		res.result = 0;
	}
    }
    
```
