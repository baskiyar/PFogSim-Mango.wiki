The mobile device manager is the file MobileDeviceManager.java with Class MobileDeviceManager. It’s located in src > edu > boun > edgecloudsim > edge_client. It has the following functions/methods.

1.	`void processCloudletReturn(SimEvent ev)`
$${\color{blue}\text{This function is used to schedule an event to run on the cloud if it satisfies }}$$ <br>
$${\color{blue}\text{requirements. Firstly, it detects if the task is sensor or is separation (producer and }}$$ <br>
$${\color{blue}\text{consumer are same). If its separation attribute is true, the wlan delay and download }}$$ <br>
$${\color{blue}\text{energy is calculated based on its destination node id. Otherwise, it is calculated }}$$ <br>
$${\color{blue}\text{based on itself. Then if the wlan delay is a positive number and less than predefined }}$$ <br>
$${\color{blue}\text{threshold, the task sends to the cloud via schedule function defined in the simEntity }}$$ <br>
$${\color{blue}\text{file. }}$$ <br>


2.	`void processOtherEvent(SimEvent ev)`
$${\color{blue}\text{It classifies the other events to 4 different case, REQUEST\\_RECEIVED\\_BY\\_CLOUD, }}$$ <br>
$${\color{blue}\text{REQUEST\\_PROCESSED\\_BY\\_CLOUD,  REQUEST\\_RECEIVED\\_BY\\_EDGE\\_DEVICE, and }}$$ <br>
$${\color{blue}\text{RESPONSE\\_RECEIVED\\_BY\\_MOBILE\\_DEVICE.}}$$ <br>
<br>
$${\color{blue}\text{For the first case, the task is directly uploaded to the cloudlet. For the second case, }}$$ <br>
$${\color{blue}\text{if current wifi location is same as actual location and wan delay is in normal range, }}$$ <br>
$${\color{blue}\text{the task is scheduled in the cloud. Otherwise, it is processed as failure due to }}$$ <br>
$${\color{blue}\text{bandwidth or mobility. For the third case, the task is submitted to the edge device }}$$ <br>
$${\color{blue}\text{directly. For the last one, it firstly calculates the cost consisting of bandwidth and }}$$ <br>
$${\color{blue}\text{execution cost. If its path is null, only calculate its own cost. Otherwise, sum up all }}$$ <br>
$${\color{blue}\text{costs of all iterated nodes. Then it calculates the distance. Finally, if the task }}$$ <br>
$${\color{blue}\text{perceived delay is longer than allowed time, the task is recorded in the rejected }}$$ <br>
$${\color{blue}\text{records. }}$$ <br>


3.	`void submitTaskToEdgeDevice(Task task, double delay)`
$${\color{blue}\text{It submits task to corresponding edge device. If the edge is nonexistent, the task is }}$$ <br>
$${\color{blue}\text{recorded by the taskRejected map. Otherwise, it is uploaded to the edge after getting }}$$ <br>
$${\color{blue}\text{its host edge id, binding cloud and task, scheduling to the edge. }}$$ <br>


4.	`void submitTask(EdgeTask edgeTask)`
$${\color{blue}\text{It submits the task to the edge or cloud. If the task’s next hop id is equal to cloud }}$$ <br>
$${\color{blue}\text{data center id, the task submits to the cloud. Otherwise,  it uploads and submits to }}$$ <br>
$${\color{blue}\text{the edge device if its wlan delay is in the normal range alongside with the tracking of }}$$ <br>
$${\color{blue}\text{uploadEnergy.}}$$ <br>

5.	`Task createTask(EdgeTask edgeTask)`
$${\color{blue}\text{It creates a new task based on the mobile device id, task length, and other }}$$ <br>
$${\color{blue}\text{parameters. }}$$ <br>


6.	`void taskEnded()`
$${\color{blue}\text{It ends the task.}}$$


7.	`void creatMobileDeviceList(int number)`
$${\color{blue}\text{It creates a list of mobile devices with the length equal to the given number. The }}$$ <br>
$${\color{blue}\text{location information of each device is the GPSVectorMobility.}}$$ <br>


8.	`ArrayList<MobileDevice> getMobileDevices()`
$${\color{blue}\text{It returns created mobile device list.}}$$


*For all other methods, they are not called by any other functions.*

