The database is the external interface for both the Ground Control Station (GCS) and FALCK. This means that the GCS does not communicate directly with FALCK. Instead the shared data is stored in the database making it available for both entities. 

_The database server runs MariaDB._

# Tables
The database contains 3 tables:
1. AED_drone_list
2. AED_requests
3. AED_smartphone_requests

# AED_drone_list
The 'AED_drone_list' table contains an overview of the UAVs in the system. 
The table has the following structure:
1. **int_id**: Internal database ID (primary, auto increment)
2. **id**: UAV ID
3. **name**: UAV Name
4. **deployments**: UAV Deployments
5. **loc_lat**: GCS Latitude
6. **loc_lng**: GCS Longitude
7. **state**: UAV State (idle, takeoff, transport, landing, landed, maintenance, and error)
8. **cur_lat**: Current UAV Latitude
9. **cur_lng**: Current UAV Longitude
10. **target_lat**: UAV Target Latitude
11. **target_lng**: UAV Target Longitude
12. **path**: UAV Path
13. **weather**: Current Weather Information
14. **comment**: Comment
15. **extra1**: Extra Information 1
16. **extra2**: Extra Information 2
17. **extra3**: Extra Information 3
18. **extra4**: Extra Information 4
19. **extra5**: Extra Information 5

# AED_requests
The 'AED_requests' table contains an overview of all the received requests. The purpose of the table is therefore to track the status of a request along with paring drones to requests.
The table has the following structure:
1. **int_id**: Internal database ID (primary, auto increment)
2. **drone_id**: ID of the assigned drone, full correlation with **AED_drone_list**->**id**
3. **request_id**: Request ID
4. **completed**:
5. **eta**: 

