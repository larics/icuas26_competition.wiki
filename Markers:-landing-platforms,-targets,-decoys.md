In the ICUAS'26 UAV Competition simulation scenario, we have three types of markers. The markers are differentiated by their ArUco ID, as follows:

* **Tag ID 0-10**: Target marker. These IDs need to be found and reported.
* **Tag ID 11-20**: Landing platform marker. These IDs denote that the landing platform is right below the marker
* **Tag ID 21+**: Decoy marker, these do not denote targets nor landing platforms. 

# Marker ID distribution
The world will have up to 10 markers denoting targets, and up to 10 markers denoting landing platforms. Total number of markers will be between 20 and 50. The number of each type of markers will not be provided before or at runtime. 
The markers will not be very close to each other, but a single obstacle (pillar) can have multiple markers of different type. 

# Landing pad location with respect to the corresponding marker
The landing pad is a 0.3 x 0.3 m box, that is positioned right below the marker. In the marker frame, the center of the box is at the location [0, -0.15, 0.15]. 

# FAQ:
> Q: Why are there no platforms in the Octomap?

The landing platforms do not interfere with connection links, so we removed them from the Octomap to make it easier to check connectivity.