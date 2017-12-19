An API has developed for accessing and updating the contents of the database.

# Add smartphone request
URL: https://www.techgen.dk/AED/add_smartphone_request.php

Type: POST request

Description: Add a request entry to the database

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

# Get UAV data
URL: https://www.techgen.dk/AED/admin/get_drone_data.php

Type: POST request

Description: Get the UAV information list or the specific information if an UAV is specified using the POST variable 'drone_id'.

POST variables:
* **drone_id**: ID of an UAV in the system

The following will be returned:
* **array**: JSON encoded array; if no UAV is specified it returns all the UAVs and if a drone is specified it returns the specific UAV. If the requested UAV does not exists 0 will be returned.

# Get requests
URL: https://www.techgen.dk/AED/admin/get_requests.php

Type: POST request

Description: Get the AED requests in the system. NOTE: includes simple filtering functionality. Does not return unapproved and rejected requests.

POST variables:
* **show_uncompleted**: (_optional_) Set this to show only uncompleted requests.

The following will be returned:
* **array**: JSON encoded array ordered by ID desc; if show_uncompleted is not set it returns all the requests. If there are no requests 0 will be returned.

# Get specific request
URL: https://www.techgen.dk/AED/admin/get_specific_request.php

Type: POST request

Description: Get the AED request entries in the system for a single requester.

POST variables:
* **request_id**: ID of the requester.

The following will be returned:
* **array**: JSON encoded array; if there are no requests 0 will be returned.

# Get specific request single
URL: https://www.techgen.dk/AED/admin/get_specific_request_single.php

Type: POST request

Description: Get the best (latest best based on location accuracy) AED request entry in the system for a single requester.

POST variables:
* **request_id**: the unique request ID.

The following will be returned:
* **array**: JSON encoded array; if there are no requests 0 will be returned.

# Get request stop
URL: https://www.techgen.dk/AED/admin/get_request_stop.php

Type: POST request

Description: Get the stopped state (terminate, abort, land) of the specified request ID.

POST variables:
* **request_id**: ID of the requester.

The following will be returned:
* **char or int**: JSON encoded char or int; (int)0 = no corresponding entry, "0" = normal, "1" = terminate, "2" = abort, "3" = land, "4" = pause landing (mission is resumes when this API returns "0" again).

# Get drone stop
URL: https://www.techgen.dk/AED/admin/get_drone_stop.php

Type: POST request

Description: Get the stopped state (terminate, abort, land) of the specified drone ID.

POST variables:
* **drone_id**: ID of the drone.

The following will be returned:
* **char or int**: JSON encoded char or int; (int)0 = no corresponding entry, "0" = normal, "1" = terminate, "2" = abort, "3" = land.

# Set UAV from pre-flight check
URL: https://www.techgen.dk/AED/admin/set_drone_preflight.php

Type: POST request

Description: Updates the relevant fields from the pre-flight check of the specified UAV; note that the GCS location is set to the current location of the drone.

POST variables:
* **drone_id**: ID of an UAV in the system
* **cur_lat**: New/Current latitude of the UAV (decimal degrees)
* **cur_lng**: New/Current longitude of the UAV (decimal degrees)
* **target_lat**: Target latitude of the UAV (decimal degrees)
* **target_lng**: Target longitude of the UAV (decimal degrees)
* **path**: New path for the UAV; clear by posting path = ''
* **weather**: New weather information for the UAV; clear by posting path = ''

The following will be returned:
* **status**: The status of the operation; 0 = no changes, 1 = database changed

# Set UAV state
URL: https://www.techgen.dk/AED/admin/set_drone_state.php

Type: POST request

Description: Updates the state of the specified UAV

POST variables:
* **drone_id**: ID of an UAV in the system
* **state**: New UAV state (see [[database wiki|Database]] for UAV states)

The following will be returned:
* **status**: The status of the operation; 0 = no changes, 1 = database changed

# Set UAV current location
URL: https://www.techgen.dk/AED/admin/set_drone_current_position.php

Type: POST request

Description: Updates the current location of the specified UAV

POST variables:
* **drone_id**: ID of an UAV in the system
* **lat**: New/Current latitude of the UAV (decimal degrees)
* **lng**: New/Current longitude of the UAV (decimal degrees)

The following will be returned:
* **status**: The status of the operation; 0 = no changes, 1 = database changed

# Set UAV target location
URL: https://www.techgen.dk/AED/admin/set_drone_target_position.php

Type: POST request

Description: Updates the target location of the specified UAV

POST variables:
* **drone_id**: ID of an UAV in the system
* **lat**: Target latitude of the UAV (decimal degrees)
* **lng**: Target longitude of the UAV (decimal degrees)

The following will be returned:
* **status**: The status of the operation; 0 = no changes, 1 = database changed

# Set UAV path
URL: https://www.techgen.dk/AED/admin/set_drone_path.php

Type: POST request

Description: Updates the path of the specified UAV

POST variables:
* **drone_id**: ID of an UAV in the system
* **path**: New path for the UAV; clear by posting path = ''

The following will be returned:
* **status**: The status of the operation; 0 = no changes, 1 = database changed

# Set UAV weather
URL: https://www.techgen.dk/AED/admin/set_drone_weather.php

Type: POST request

Description: Updates the weather of the specified UAV

POST variables:
* **drone_id**: ID of an UAV in the system
* **weather**: New weather information for the UAV; clear by posting path = ''

The following will be returned:
* **status**: The status of the operation; 0 = no changes, 1 = database changed

# Set UAV comment
URL: https://www.techgen.dk/AED/admin/set_drone_comment.php

Type: POST request

Description: Updates the comment of the specified UAV

POST variables:
* **drone_id**: ID of an UAV in the system
* **comment**: New comment for the UAV; clear by posting path = ''

The following will be returned:
* **status**: The status of the operation; 0 = no changes, 1 = database changed

# Set request completed
URL: https://www.techgen.dk/AED/admin/set_request_completed.php

Type: POST request

Description: Updates the completed state of the specified request; automatically sets the time and date for the completion.

POST variables:
* **request_id**: ID of a request in the system
* **completed**: (_optional_) Set completed status; 0 = not completed, 1 = completed

The following will be returned:
* **status**: The status of the operation; 0 = no changes, 1 = database changed

# Set request drone ID and ETA
URL: https://www.techgen.dk/AED/admin/set_request_drone_eta.php

Type: POST request

Description: Updates the drone ID and ETA of the specified request. NOTE: if ETA is not specified then it calculates based on straight line calculations.

POST variables:
* **request_id**: ID of a request in the system
* **drone_id**: (_optional_) Set assigned drone ID; 0 = no drone assigned
* **eta**: (_optional_) Set ETA; 0 = no ETA

The following will be returned:
* **status**: The status of the operation; 0 = no changes, 1 = database changed

# Approve request
URL: https://www.techgen.dk/AED/admin/approve_request.php

Type: GET request

Description: Approve the request specified.

GET variables:
* **request_id**: ID of a request in the system
* **page**: redirection page

The following will be returned:
* **redirect**: the script automatically redirects to the page specified

# Disapprove request
URL: https://www.techgen.dk/AED/admin/disapprove_request.php

Type: GET request

Description: Disapproved the request specified.

GET variables:
* **request_id**: ID of a request in the system
* **page**: redirection page

The following will be returned:
* **redirect**: the script automatically redirects to the page specified

# Reject request
URL: https://www.techgen.dk/AED/admin/reject_request.php

Type: GET request

Description: Reject the request specified.

GET variables:
* **request_id**: ID of a request in the system
* **page**: redirection page

The following will be returned:
* **redirect**: the script automatically redirects to the page specified

# Complete request
URL: https://www.techgen.dk/AED/admin/complete_request.php

Type: GET request

Description: Complete the request specified.

GET variables:
* **request_id**: ID of a request in the system
* **page**: redirection page

The following will be returned:
* **redirect**: the script automatically redirects to the page specified