# Simple implementation
A very simple path planner has been implemented. It provides a service which take the current position of the drone (origin) and the goal as arguments.

The generated path is:
* a takeoff at the origin to a predefined height
* one waypoint to reach the goal
* a landing at the goal

**How to use**
1. Call the service /path_planner/plan with origin and goal to start planning. Responds 1 (error) if another planning is in progress. Responds 0 (success) if a new planning is started.
2. The path is published onto topic /path_planner/path when ready.

# Advanced implementation A*
A path planner using A* has been implemented. It provides a service which take the current position of the drone (start) and the goal as arguments.
The planner uses the geofence points for path planning. But before doing so it shrinks the geofence so that a new inner geofence is created. All the nodes from the inner geofence capable of seeing each other, without crossing the geofence, are connected. The points from this inner geofence is then used as nodes for the A*-algorithm. If there is more than 900meters between two waypoints, a new waypoint is interpolated in between the two. To acheive a faster landing, the planner interpolates a new waypoint 10m before the goal waypoint, and the waypoint above the goal is decreased in altitude.

The shrinking part is acheived by taking three points from the geofence at a time. Then a vector is created between the first and the second point, and another vector between the third and the second point. These to vectors are then added together and converted into a unit-vector. The new shrinked point is now created by taking the middle point, adding the unit-vector and multiplying by the shrink distance.

The generated path is:
* A takeoff at the origin to a predefined height
* All the waypoints in between from the pathplanner
* One additional waypoint 10 meters from the goal
* One additional waypoint above the goal in a lower altitude
* A landing at the goal

**How to use**
1. Call the service /path_planner/plan with origin and goal to start planning. Responds 1 (error) if another planning is in progress. Responds 0 (success) if a new planning is started.
2. The path is published onto topic /path_planner/path when ready.

**How to use the class**
1. Create a object of the geofence class.
2. Create a object of the pathplanner class.
The pathplanner class takes the following four arguments: A reference to the geofence object, flight height, max distance between waypoints and a measure in meters telling how much the geofence should be shrinked.
3. Load a geofence into the geofence-object with the set_fence_csv().
4. Set the nodes used for pathplanning with the set_nodes() method of the pathplanner-object.
5. Start the pathplanning by using the method plan_path(start_point, goal_point), which returns the planned path.




