Several webpages have been developed to ease viewing and managing data in the database.

# [Request AED](https://www.techgen.dk/AED/)
_Developed to fit a smartphone screen_
This webpage is the interface for the user needing an AED delivered to their location. The webpage collects 20 positions for the requester when the button 'REQUEST AED' is clicked using JavaScript embedded inside the HTML webpage. The position is automatically posted to the database API and allows for dynamic position collection. Alongside posting position information, deployment status and Estimated Time of Arrival etc. is received by the JavaScript using the 'get_aed_info.php' API.

# [AED UAVs](https://www.techgen.dk/AED/admin/show_drones.php)
This webpage shows selection information for all the UAVs in the system.

# [AED Requests](https://www.techgen.dk/AED/admin/show_requests.php)
This webpage shows the received AED requests in a color coded table based on the completed state of the request.

# [AED Request](https://www.techgen.dk/AED/admin/show_request.php)
This webpage shows all the position information for a single request id along with a map showing the latest and best position. The request id is passed on using a GET request with the label 'id'; ex. https://www.techgen.dk/AED/admin/show_request.php?id=REQUESTID where REQUESTID is the request id.

# [Database exception log](https://www.techgen.dk/AED/admin/db.log)
This a per say not a real webpage but a log placed on the server and therefore viewable through a browser.