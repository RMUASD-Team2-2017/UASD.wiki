_NOTE: The geofence is implemented as a class that may or may not use ROS. It currently uses ROS for printing, but if this is removed ROS is not required._

# Idea
The geofence is based on a simple principle of crossing lines (rays) as explained by http://geomalgorithms.com/a03-_inclusion.html who refers to it as the crossing number. The code is inspired by https://wrf.ecse.rpi.edu//Research/Short_Notes/pnpoly.html. The idea is to construct all possible rays emerging from a point. All such rays will eventually end outside the polygon.

count the number of intersections between all rays emerging from the that any ray from a point may end up outside the polyg