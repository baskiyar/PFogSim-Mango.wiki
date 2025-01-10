The mobile device manager is the file MobileDeviceManager.java with Class MobileDeviceManager. It’s located in src > edu > boun > edgecloudsim > edge_client. It has the following functions/methods.

1.	`void processCloudletReturn(SimEvent ev)`
$${\color{blue}\text{This function is used to schedule an event to run on the cloud if it satisfies requirements. Firstly, it detects if the task is sensor or is separation (producer and consumer are same). If its separation attribute is true, the wlan delay and download energy is calculated based on its destination node id. Otherwise, it is calculated based on itself. Then if the wlan delay is a positive number and less than predefined threshold, the task sends to the cloud via schedule function defined in the simEntity file. }}$$


2.	`void processOtherEvent(SimEvent ev)`
$${\color{blue}\text{It classifies the other events to 4 different case, REQUEST RECEIVED BY CLOUD, REQUEST PROCESSED BY CLOUD,  REQUEST RECEIVED BY EDGE DEVICE, and RESPONSE RECEIVED BY MOBILE DEVICE. For the first case, the task is directly uploaded to the cloudlet. For the second case, if current wifi location is same as actual location and wan delay is in normal range, the task is scheduled in the cloud. Otherwise, it is processed as failure due to bandwidth or mobility. For the third case, the task is submitted to the edge device directly. For the last one, it firstly calculates the cost consisting of bandwidth and execution cost. If its path is null, only calculate its own cost. Otherwise, sum up all costs of all iterated nodes. Then it calculates the distance. Finally, if the task perceived delay is longer than allowed time, the task is recorded in the rejected records. 
}}$$

3.	`void submitTaskToEdgeDevice(Task task, double delay)`
$${\color{blue}\text{It submits task to corresponding edge device. If the edge is nonexistent, the task is recorded by the taskRejected map. Otherwise, it is uploaded to the edge after getting its host edge id, binding cloud and task, scheduling to the edge. }}$$


4.	`void submitTask(EdgeTask edgeTask)`
$${\color{blue}\text{It submits the task to the edge or cloud. If the task’s next hop id is equal to cloud data center id, the task submits to the cloud. Otherwise,  it uploads and submits to the edge device if its wlan delay is in the normal range alongside with the tracking of uploadEnergy.}}$$


5.	`Task createTask(EdgeTask edgeTask)`
$${\color{blue}\text{It creates a new task based on the mobile device id, task length, and other parameters. }}$$


6.	`void taskEnded()`
$${\color{blue}\text{It ends the task.}}$$


7.	`void creatMobileDeviceList(int number)`
$${\color{blue}\text{It creates a list of mobile devices with the length equal to the given number. The location information of each device is the GPSVectorMobility}}$$


8.	`ArrayList<MobileDevice> getMobileDevices()`
$${\color{blue}\text{It returns created mobile device list}}$$


__For all other methods, they are not called by any other functions.__

