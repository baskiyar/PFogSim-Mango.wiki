It’s the file MobileDevice.java with Class MobileDevice. It’s located in src > edu > auburn > pFogSim > util. It has the
following functions/methods

1.	`SimLogger.TASK_STATUS getAssignHostStatus()`

$${\color{blue}\text{It returns the task status of the assignHostStatus, which is a private variable defined within MobileDevice.}}$$

2.	`void setAssignHostStatus(SimLogger.TASK_STATUS assignHostStatus)`

$${\color{blue}\text{It sets the assignHostStatus to be one of 13 predefined values defined in SimLogger class.}}$$


3.	`LinkedList<NodeSim> getPath()`

$${\color{blue}\text{The NodeSim is a class including edges array list, location, wifiaccess Boolean value, }}$$ <br>
$${\color{blue}\text{moving Boolean value, and wlan id. }}$$ <br>
$${\color{blue}\text{It returns the linked list of defined value, path, within the MobileDevice class,}}$$ <br>

4.	`void setPath(LinkedList<NodeSim> path)`

$${\color{blue}\text{It sets the path value. }}$$


5.	`MobileDevice(int id, SimSettings.APP_TYPES _appType)`

$${\color{blue}\text{This constructor sets the mobile device id and app types. The app types include 7 }}$$ <br>
$${\color{blue}\text{different scenarios which are defined in the application xml file.}}$$ <br>

6.	`Location getLocation()`

$${\color{blue}\text{It returns the device location, which includes information of xPos, yPos, altitude, servingWlanID, bandwidth, and placetype. 
}}$$

7.	`void setLocation(Location location)`

$${\color{blue}\text{It sets the location information.}}$$


8.	`MobileDevice(Location loc, int id)`

$${\color{blue}\text{This constructor set the mobile device location and its id. 
}}$$

9.	`void setHost(EdgeHost _host)`

$${\color{blue}\text{This sets the edgehost, which includes detailed settings for the edge, such as location, }}$$ <br>
$${\color{blue}\text{level, costPerBW, costPerSec, puddleID, parent edgehost, children edgehost array list, }}$$ <br>
$${\color{blue}\text{reserveBW, reserveMips, and customers arraylist. }}$$ <br>


10.	`void setId(int _id)`

$${\color{blue}\text{It sets the mobile device id.
}}$$

11.	`int getId()`

$${\color{blue}\text{It gets the current mobile device id.}}$$


12.	`EdgeHost getHost()`

$${\color{blue}\text{It gets the host information, which is described in item 9.
}}$$

13.	`double getBWRequirement()`

$${\color{blue}\text{It gets bandwidth information, which is calculated as the following formula.}}$$ <br>
$${\color{blue}\text{Bandwidth requirement = 1 / (Poisson mean inter-arrival rate (seconds) * (data_upload }}$$ <br>
$${\color{blue}\text{(KB)+ data_download (KB)) ).}}$$ <br>


14.	`long getTaskLengthRequirement()`

$${\color{blue}\text{It gets task length information, which is calculates as the following formula.}}$$ <br>
$${\color{blue}\text{Length = 1 / (Poisson mean inter-arrival rate (seconds) * task length (million }}$$ <br>
$${\color{blue}\text{instructions))}}$$ <br>


15.	`double getLatencyRequirement()`

$${\color{blue}\text{It returns the delay sensitivity (seconds).}}$$


16.	`void makeReservation()`

$${\color{blue}\text{For each node in the nodeSim linked list, it will get the host information via the }}$$ <br>
$${\color{blue}\text{findHostByWlanId function from edgeServerManager class. Then set its bandwidth }}$$ <br>
$${\color{blue}\text{information by serverveBW function. Finally, it will set AssignHostStatus to be one of 13 }}$$ <br>
$${\color{blue}\text{predefined values defined in SimLogger class.}}$$ <br>


17.	`SimSettings.APP_TYPES getAppType()`

$${\color{blue}\text{It returns the application scenario.
}}$$

18.	`void setAppType(SimSettings.APP_TYPES appType)`

$${\color{blue}\text{It sets the application scenario.}}$$


*For all other methods, they are not called by any other functions.*


