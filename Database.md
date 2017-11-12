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
3. **name**: UAV name
4. **deployments**: UAV Deployments
5. **loc_lat**: GCS latitude (decimal degrees)
6. **loc_lng**: GCS longitude (decimal degrees)
7. **state**: UAV state; idle, takeoff, transport, landing, landed, maintenance, and error
8. **cur_lat**: Current UAV latitude (decimal degrees)
9. **cur_lng**: Current UAV longitude (decimal degrees)
10. **target_lat**: UAV target latitude (decimal degrees)
11. **target_lng**: UAV target longitude (decimal degrees)
12. **path**: UAV Path
13. **weather**: Current weather information
14. **comment**: Comment
15. **extra1**: Extra information 1
16. **extra2**: Extra information 2
17. **extra3**: Extra information 3
18. **extra4**: Extra information 4
19. **extra5**: Extra information 5

# AED_requests
The 'AED_requests' table contains an overview of all the received requests (1 entry for each requester). The purpose of the table is therefore to track the status of a request along with paring drones to requests.
The table has the following structure:
1. **int_id**: Internal database ID (primary, auto increment)
2. **drone_id**: ID of the assigned drone, full correlation with **AED_drone_list**->**id**
3. **request_id**: Request ID, full correlation with **AED_smartphone_requests**->**id**
4. **time**: GMT timestamp (format: yyyyMMddHHmm)
4. **completed**: Request status; 0 = request received or in progress, date (format: yyyyMMddHHmm) = request completed
5. **eta**: Estimated Time of Arrival to target location
6. **approved**: Request approval field (0 = not approved, 2 = rejected, time = approved)
6. **stopped**: Request approval field (0 = normal / not stopped, 1 = terminate, 2 = abort, 3 = land)


# AED_smartphone_requests
The 'AED_smartphone_requests' table contains all the requests (can hold multiple entries for each requester) received from the webpage / smartphone interface. Since the position of the requester can change both in regards to location and precision this table is able to contain multiple entries for each requester. It is the purpose of the GCS to chose the right position entry or a combination of these.
The table has the following structure:
1. **int_id**:  Internal database ID (primary, auto increment)
2. **id**: Unique ID of the requester, does not change. The ID is constructed as a MD5 hash of the GPS timestamp (of the first received position from the requester), the requester IP, and the user agent (browser information).
3. **loc_lat**: Latitude of request (decimal degrees)
4. **loc_lng**: Longitude of request (decimal degrees)
5. **req_time**: GMT timestamp (format: yyyyMMddHHmm)
6. **timestamp**: GPS timestamp of request
7. **loc_accuracy**: Location accuracy
8. **altitude**: Altitude of request
9. **altitude_accuracy**: Altitude accuracy




