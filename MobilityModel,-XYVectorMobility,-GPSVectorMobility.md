The mobilityModel is  the file MobilityModel.java with Class mobilityModel. It’s located in src > edu > auburn > pFogSim > Mobility. It has the following functions/methods.

1.	`MobilityModel(int _numberOfMobileDevices, double _simulationTime)`
$${\color{blue}\text{The constructor sets the  numberOfMobileDevices and simulationTime parameters }}$$ <br>
$${\color{blue}\text{defined within this class.}}$$ <br>


2.	`int getNumberOfMobileDevices()`
$${\color{blue}\text{It returns the NumberOfMobileDevices.}}$$ <br>

3.	`void setNumberOfMobileDevices(int numberOfMobileDevices)`
$${\color{blue}\text{It sets the numberOfMobileDevices.}}$$ <br>

4.	`double getSimulationTime()`
$${\color{blue}\text{It gets the simulationTime.}}$$ <br>

5.	`void setSimulationTime(double simulationTime)`
$${\color{blue}\text{It sets the simulationTime.}}$$ <br>

*It also includes the following abstract functions.*<br>
Location getLocation(int deviceId, double time); <br>
int getWlanId(int deviceId, double time);<br>
int getWlanId(int deviceId);<br>
int getSize();<br>
int getTreeMapSize();<br>

The XYVectorMobility is  the file XYVectorMobility.java with Class XYVectorMobility. It’s located in src > edu > auburn > pFogSim > Mobility. It has the following functions/methods

1.	`void initialize()`
This function is aimed at initializing two list with treemap datatype as its element, treeMapArray and userTreeMapArray. Fot each data of type treemap, it includes simulated time (double value) as first element, and location (wlan_id, x_pos, y_pos, altitude) as the second element. 

It creates the accessPoints list firstly, which all elements are wireless access points based on its WifiAcc attribute. Then for each of the mobile devices, it creates a treemap datatype where 10 is its simulation time by default and the location information is from a randomly selected wireless access point from accessPoints. Then all treemap datatypes combine to form treeMapArray and userTreeMapArray.

Then elements within treeMapArray and userTreeMapArray need to be adjusted so that the simulate time (first number) can be greater than default simulated time (). If the device is moving, each adjustment moves 5 meter to a random latitude, longitude, and altitude direction. If it moves beyond the boundary, it will move along the opposite direction. If the device does not move, just add its simulation time. 

2.	`Location getLocation(int deviceId, double time)`
It returns location of current mobile device based on id and simulation time.

3.	`int getWlanId(int deviceId, double time)`
It returns wlan id based on id and simulation time, which is the first value of the location array.

4.	`int getWlanId(int deviceId)`
It returns wlan id based on id

5.	`int getSize ()`
It returns tree size
 
6.	`int getTreeMapSize()`
It returns tree size

7.	`void setNetwork(NetworkTopology network)`
It assigns the network topology to the network parameter within this class. 

*For all other methods, they are not called by any other functions.*


The GPSVectorMobility is the file GPSVectorMobility.java with Class GPSVectorMobility. It’s located in src > edu > auburn > pFogSim > Mobility. It has the following functions/methods

1.	`void initialize()`
This part is similar to the initialize function within XYVectorMobility. Both can be divided into two parts, the initialization of the treeMapArray and userTreeMapArray, and the increase of simulation time for the two arrays. The only difference lies in the first part, the initialization of two tree map arrays. In this initialize() function, it considers if the mobile device can be assigned as the layer 1 nodes at 1:1 ratio. If not, this is same as the initialize() function within XYVectorMobility. Otherwise, the wlanID within the location will be replaced by the mobile device labeled as level 1 instead of the accessPoints. 

*For all other methods, they are same as ones within XYVectorMobility.*




