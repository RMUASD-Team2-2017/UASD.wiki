An API has developed for accessing and updating the contents of the database.

# Add smartphone request
URL: https://www.techgen.dk/AED/add_smartphone_request.php

Type: POST request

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