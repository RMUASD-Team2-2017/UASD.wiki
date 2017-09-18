_NOTE: The geofence is implemented as a class that may or may not use ROS. It currently uses ROS for printing, but if this is removed ROS is not required._

# Idea
The geofence is based on a simple principle of crossing lines (rays) as explained by http://geomalgorithms.com/a03-_inclusion.html who refers to it as the crossing number. The code is inspired by https://wrf.ecse.rpi.edu//Research/Short_Notes/pnpoly.html. The idea is to construct all possible rays emerging from a point. A ray emerging from any point will eventually end outside the polygon whether the point is in or outside the polygon. The inclusion in a polygon may then be decided by simply counting the number of intersections between all rays, emerging from a point, and the edges of the polygon. An odd number of intersections is equivalent to the point being inside the polygon, while an even number means that the point is outside the polygon.

