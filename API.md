An API has developed for accessing and updating the contents of the database.

# Add smartphone request
URL: https://www.techgen.dk/AED/add_smartphone_request.php

Type: POST request

Description: Add an request entry to the database

POST variables:
* **lat**: Latitude (decimal degrees)
* **lng**: Longitude (decimal degrees)
* **GPS_timestamp**: GPS timestamp
* **loc_accuracy**: Location accuracy
* **altitude**: Altitude
* **altitude_accuracy**: Altitude accuracy
* **first_GPS_timestamp**: First GPS timestamp; used for generating the unique request ID

The following will be returned (primarily to be used on the requesters webpage):
* **ETA**: The Estimated Time of Arrival for the AED UAV
* **AED_status**: The status of the AED; either 'dispatching' or 'dispatched'

# Get drone data
URL: https://www.techgen.dk/AED/get_drone_data.php

Type: POST request

Description: Get the UAV information list or a the specific information is a UAV is specified using the POST variable 'drone_id'.

POST variables:
* **drone_id**: ID of an UAV in the system

The following will be returned (primarily to be used on the requesters webpage):
* **array**: JSON encoded array; if no UAV is specified it returns all the UAVs and if a drone is specified it returns the specific UAV. If the requested UAV does not exists 0 will be returned.


