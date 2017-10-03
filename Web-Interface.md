# Current state
The node is a MVP solution which only has the basic needed functionality. The database has more features that are considered nice to have at the moment and the implementation of these are thus postponed for now.

# Functionality
The web_interface_node consists of the web_interface_node.py which wraps the class web_inteface.py. 

web_interface.py uses the requests library as a REST-client to access the database on the urls specified in the wiki using basic authentication. The supported functionality is:
* get deploy requests
* set preflight data
* set uav state
* set current location
* set drone id and eta (for a given AED request)
* set mission completed

The functionality is exposed to the gcs system as topics from web_interface_node.py as described in the table below:
* Deploy requests are pulled at a rate of 1 Hz at the get_requests_url. Whenever a requests is received, the position is pulled from get_specific_request_single_url and published onto the topic **/web_interface/deploy_request**. 

# Dependencies
Install requests for python:
```
pip install requests
```