It’s a file DataInterpreter.java with Class DataInterpreter. It’s located in src > edu > util. It has the following functions/methods: 
1.	`double measure(double lat1, double lon1, double lat2, double lon2) `
$${\color{blue}\text{This function uses longitude and latitude of two given points and returns the distance between them in meter.}}$$

$${\color{blue}\text{}}$$

It’s the file MobileDevice.java with Class MobileDevice. It’s located in src > edu > auburn > pFogSim > util. It has the
following functions/methods

1.	`SimLogger.TASK_STATUS getAssignHostStatus()`
$${\color{blue}\text{It returns the task status of the assignHostStatus, which is a private variable defined within MobileDevice}}$$

2.	`void setAssignHostStatus(SimLogger.TASK_STATUS assignHostStatus)`
$${\color{blue}\text{It sets the assignHostStatus to be one of 13 predefined values defined in SimLogger class}}$$


3.	`LinkedList<NodeSim> getPath()`
$${\color{blue}\text{The NodeSim is a class including edges array list, location, wifiaccess Boolean value, moving Boolean value, and wlan id. It returns the linked list of defined value, path, within the MobileDevice class}}$$


4.	void setPath(LinkedList<NodeSim> path)
It sets the path value. 

5.	MobileDevice(int id, SimSettings.APP_TYPES _appType)
This constructor sets the mobile device id and app types. The app types include 7 different scenarios which are defined in the application xml file.

6.	Location getLocation()
It returns the device location, which includes information of xPos, yPos, altitude, servingWlanID, bandwidth, and placetype. 

7.	void setLocation(Location location)
It sets the location information.

8.	MobileDevice(Location loc, int id)
This constructor set the mobile device location and its id. 

9.	void setHost(EdgeHost _host)
This sets the edgehost, which includes detailed settings for the edge, such as location, level, costPerBW, costPerSec, puddleID, parent edgehost, children edgehost array list, reserveBW, reserveMips, and customers arraylist. 

10.	void setId(int _id)
It sets the mobile device id.

11.	int getId()
It gets the current mobile device id.

12.	EdgeHost getHost()
It gets the host information, which is described in item 9.

13.	double getBWRequirement()
It gets bandwidth information, which is calculated as the following formula.
Bandwidth requirement = 1 / (Poisson mean inter-arrival rate (seconds) * (data_upload (KB)+ data_download (KB)) )

14.	long getTaskLengthRequirement()
It gets task length information, which is calculates as the following formula.
Length = 1 / (Poisson mean inter-arrival rate (seconds) * task length (million instructions))

15.	double getLatencyRequirement()
It returns the delay sensitivity (seconds)

16.	void makeReservation()
For each node in the nodeSim linked list, it will get the host information via the findHostByWlanId function from edgeServerManager class. Then set its bandwidth information by serverveBW function. Finally, it will set AssignHostStatus to be one of 13 predefined values defined in SimLogger class.

17.	SimSettings.APP_TYPES getAppType()
It returns the application scenario

18.	void setAppType(SimSettings.APP_TYPES appType)
It sets the application scenario
