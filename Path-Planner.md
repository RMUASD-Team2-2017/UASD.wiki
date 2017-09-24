# Simple implementation
A very simple path planner has been implemented. It provides a service which take the current position of the drone (origin) and the goal as arguments.

The generated path is:
* a takeoff at the origin to a predefined height
* one waypoint to reach the goal
* a landing at the goal

**How to use**
1. Call the service /path_planner/plan with origin and goal to start planning. Responds 1 (error) if another planning is in progress. Responds 0 (success) if a new planning is started.
2. The path is published onto topic /path_planner/path when ready.
