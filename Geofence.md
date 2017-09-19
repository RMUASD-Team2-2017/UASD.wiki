_NOTE: The geofence is implemented as a class that may or may not use ROS. It currently uses ROS for printing, but if this is removed ROS is not required._

# Limitations
* The geofence uses 2D polygons that are extended to 3D using a height parameter.
* A point on the edge of a polygon may either appear inside or outside. The behaviour on the edge is not persistent.

# Dependencies
The geofence requires GeographicLib which may be downloaded [here](https://sourceforge.net/projects/geographiclib/files/distrib/GeographicLib-1.48.tar.gz/download). An installation guide is available [here](https://geographiclib.sourceforge.io/html/install.html). Make sure to use the cmake instructions. Stick to the defaults without installing the additional stuff.

# Idea
The geofence is based on a simple principle of crossing lines (rays) as explained by http://geomalgorithms.com/a03-_inclusion.html who refers to it as the crossing number. The code is inspired by https://wrf.ecse.rpi.edu//Research/Short_Notes/pnpoly.html. The idea is to construct all possible rays emerging from a point. A ray emerging from any point will eventually end outside the polygon whether the point is in or outside the polygon. The inclusion in a polygon may then be decided by simply counting the number of intersections between all rays, emerging from a point, and the edges of the polygon. An odd number of intersections is equivalent to the point being inside the polygon, while an even number means that the point is outside the polygon. See: http://geomalgorithms.com/cn1.gif
# Implementation
The implemented class is heavily based on the method inside_polygon() which implements the functionality described in https://wrf.ecse.rpi.edu//Research/Short_Notes/pnpoly.html translated to c++ to check whether a **position is inside** the geofence. **Obstacles** are tested in the same manner while just negating the result of inside_polygon(). Obstacles further have a height which a 3D position must be above to be clear of the obstacle, if it should inside the planar part of the obstacle. The class also implements a method to **test the inclusion of an edge** between two positions with a defined step size to support path planning.

# Use
* Instantiate an object
* Set the fence (and eventual obstacles)
* Test point or edge using point_legal or edge_legal

Make sure to use the point and obstacles data structures as seen in geofence.h.