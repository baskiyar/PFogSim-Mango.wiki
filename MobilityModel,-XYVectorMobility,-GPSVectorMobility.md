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
$${\color{blue}\text{This function is aimed at initializing two list with treemap datatype as its element, }}$$ <br>
$${\color{blue}\text{treeMapArray and userTreeMapArray. Fot each data of type treemap, it includes }}$$ <br>
$${\color{blue}\text{simulated time (double value) as first element, and location (wlan\\_id, x\\_pos, y\\_pos, }}$$ <br>
$${\color{blue}\text{altitude) as the second element. }}$$ <br>
$${\color{blue}\text{It creates the accessPoints list firstly, which all elements are wireless access points }}$$ <br>
$${\color{blue}\text{based on its WifiAcc attribute. Then for each of the mobile devices, it creates a treemap }}$$ <br>
$${\color{blue}\text{datatype where 10 is its simulation time by default and the location information is from }}$$ <br>

$${\color{blue}\text{a randomly selected wireless access point from accessPoints. Then all treemap }}$$ <br>
$${\color{blue}\text{datatypes combine to form treeMapArray and userTreeMapArray.}}$$ <br>
$${\color{blue}\text{Then elements within treeMapArray and userTreeMapArray need to be adjusted so that }}$$ <br>
$${\color{blue}\text{the simulate time (first number) can be greater than default simulated time (). If the }}$$ <br>
$${\color{blue}\text{device is moving, each adjustment moves 5 meter to a random latitude, longitude, and }}$$ <br>
$${\color{blue}\text{altitude direction. If it moves beyond the boundary, it will move along the opposite }}$$ <br>
$${\color{blue}\text{direction. If the device does not move, just add its simulation time. }}$$ <br>


2.	`Location getLocation(int deviceId, double time)`
$${\color{blue}\text{It returns location of current mobile device based on id and simulation time.}}$$ <br>

3.	`int getWlanId(int deviceId, double time)`
$${\color{blue}\text{It returns wlan id based on id and simulation time, which is the first value of the location }}$$ <br>
$${\color{blue}\text{array.}}$$ <br>

4.	`int getWlanId(int deviceId)`
$${\color{blue}\text{It returns wlan id based on id.}}$$ <br>

5.	`int getSize ()`
$${\color{blue}\text{It returns tree size.}}$$ <br>
 
6.	`int getTreeMapSize()`
$${\color{blue}\text{It returns tree size.}}$$ <br>

7.	`void setNetwork(NetworkTopology network)`
$${\color{blue}\text{It assigns the network topology to the network parameter within this class. }}$$ <br>

*For all other methods, they are not called by any other functions.*


The GPSVectorMobility is the file GPSVectorMobility.java with Class GPSVectorMobility. It’s located in src > edu > auburn > pFogSim > Mobility. It has the following functions/methods

1.	`void initialize()`
$${\color{blue}\text{This part is similar to the initialize function within XYVectorMobility. Both can be divided }}$$ <br>
$${\color{blue}\text{into two parts, the initialization of the treeMapArray and userTreeMapArray, and the }}$$ <br>
$${\color{blue}\text{increase of simulation time for the two arrays. The only difference lies in the first part, }}$$ <br>
$${\color{blue}\text{the initialization of two tree map arrays. In this initialize() function, it considers if the }}$$ <br>
$${\color{blue}\text{mobile device can be assigned as the layer 1 nodes at 1:1 ratio. If not, this is same as the }}$$ <br>
$${\color{blue}\text{initialize() function within XYVectorMobility. Otherwise, the wlanID within the location }}$$ <br>
$${\color{blue}\text{will be replaced by the mobile device labeled as level 1 instead of the accessPoints. 

}}$$ <br>

*For all other methods, they are same as ones within XYVectorMobility.*




