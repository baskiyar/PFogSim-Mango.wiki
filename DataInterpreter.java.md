It’s a file DataInterpreter.java with Class DataInterpreter. It’s located in src > edu > util. It has the following functions/methods: 
1.	`double measure(double lat1, double lon1, double lat2, double lon2) `
$${\color{blue}\text{This function uses longitude and latitude of two given points and returns the distance between them in meter.}}$$
2.	`double measure(double lat1, double lon1, double alt1, double lat2, double lon2, double alt2)`
$${\color{blue}\text{This function uses longitude, latitude, and altitude of 2 points and returns the distance in meter.}}$$ <br>$${\color{red}\text{It is not mentioned that the returned value is distance in meter. From the code, it is clear that it uses}}$$<br> $${\color{red}\text{measure(double lat1, double lon1, double lat2, double lon2)  to get distance based on longitude and latitude and,}}$$<br> $${\color{red}\text{thereafter, it uses Pythagoras formula to incorporate altitude. It seems that altitudes must be provided in meter.}}$$
3.	`void readFile()` 
$${\color{blue}\text{This method reads these csv files: "Google\\_Cloud\\_DC.csv", "Chicago\\_CityHall.csv", "Chicago\\_Universities.csv", "Chicago\\_Wards.csv",}}$$ $${\color{blue}\text{ "Chicago\\_Libraries.csv", "Chicago\\_Connect.csv", "Chicago\\_Schools.csv" as required and generates two xml files:}}$$<br> $${\color{blue}\text{node\\_test.xml and links\\_test.xml.}}$$<br>
$${\color{blue}\text{For links, this method also creates links to the nearest node that is one level higher. Left and right latencies are calculated by}}$$<br> $${\color{blue}\text{ multiplying the distance between the points by 0.01.}}$$<br> $${\color{red}\text{We need to find the basis for using 0.01.}}$$ 
4.	`DataInterpreter()` <br>
$${\color{blue}\text{This is the constructor that carries out initialization and generation of 2 xml files as mentioned in readFile.}}$$ 
5.	`double[] getSimulationSpace()` 
$${\color{blue}\text{This function returns minimum longitude, maximum longitude, minimum latitude, and maximum latitude as a tuple.}}$$
6.	`int getMaxLevels()` <br>
$${\color{blue}\text{This function returns Maximum Level which is hard coded as 7 in this file.}}$$
7.	`String getInputType()`<br>
$${\color{blue}\text{This function returns inputType which is declared as “gps” in this file.}}$$
8.	`boolean areMobileDevicesMoving()`
$${\color{blue}\text{This function returns Boolean value about the mobility of mobile devices for the simulation.}}$$
9.	`void initialize()` <br>
$${\color{blue}\text{In the comments for this method, we have –}}$$
* Initialize() method.
* the great beast...
* 
* this is where we define the specs for the machines on the network.
* if you have a file to read these from go ahead, we, however, are defining them by hand.
* the first dimension of the array represents the fog layer
* the second dimension represents the particular attribute
* 
*   0 - architecture
*   1 - operating systems
*   2 - virtual machine manager
*   3 - cost per Bandwidth
*   4 - cost per second
*   5 - cost per memory -- we don't actually use this 
*   6 - cost per storage -- we don't actually use this
*   7 - is node a wifi access point
*   8 - is fog node moving
*   9 - number of cores for the machine
*  10 - million instructions per second (mips)
*  11 - ram
*  12 - storage
*  13 - bandwidth - Kbps
*  14 - idle power consumption of router (watt)
*  15 - energy for downloads (nJ/bit)
*  16 - energy for uploads (nJ/bit). IF DOWNLOAD AND UPLOAD nJ/bit BECOME DIFFERENT FOR ANY LAYER, CHANGE getDownloadEnergy in EnergyModel.java
*  17 - max power consumption of router (watt)
*  18 - idle power consumption of fog node (watt)
*  19 - max power consumption of fog node (watt)<br>
 $${\color{blue}\text{In this method, following constants have been defined:}}$$<br>
$${\color{blue}\text{double tenGbRouterCost = 151.67/2692915200.0 * 100; // \\$/Mb numbers taken from }}$$<br>
$${\color{blue}\text{cisco ASR 901 10G router at \\$151.67 per month}}$$<br>
$${\color{blue}\text{double oneGbRouterCost = 88.23/269291520.0 * 100; // \\$/Mb numbers taken from }}$$<br>
$${\color{blue}\text{cisco ASR 901 1G router at \\$88.23 per month}}$$<br>
$${\color{blue}\text{double hundredGbRouterCost = 646.51/26929152000.0 * 100; // \\$/Mb numbers taken from }}$$<br>
$${\color{blue}\text{cisco ASR 1013 100G router at \\$646.51 per month}}$$<br>
$${\color{red}\text{The number in the denominator is unclear. If we consider 1 Gb router, maximum data transfer per month can be }}$$<br>
$${\color{red}\text{about 1000 * 60 * 60 * 24 * 30 Mb = 2,592,000,000 Mb, but the denominator has 269,291,520.}}$$
10.	`int getMAX_LEVELS()` <br>
$${\color{blue}\text{This returns the MAX\\_LEVELS that has been assigned at the top in this java page.}}$$
11.	`void setMAX_LEVELS(int mAX_LEVELS)` <br>
$${\color{blue}\text{This method sets the MAX\\_LEVELS.}}$$
12.	`String[] getFiles()` <br>
$${\color{blue}\text{This returns files.}}$$
13.	`void setFiles(String[] files)` <br>
$${\color{blue}\text{This method sets files.}}$$
14.	`String[][] getNodeSpecs()`<br>
$${\color{blue}\text{This method returns nodeSpecs.}}$$
15.	`void setNodeSpecs(String[][] nodeSpecs)` <br>
$${\color{blue}\text{This method sets nodeSpecs.}}$$
16.	`static ArrayList<Double[]> getNodeList()` <br>
$${\color{blue}\text{This method returns nodeList.}}$$
17.	`void setNodeList(ArrayList<Double[]> nodeList)`<br>
$${\color{blue}\text{This method sets nodeList.}}$$
18.	`ArrayList<Double[]> getTempList()` <br>
$${\color{blue}\text{This method returns tempList.}}$$
19.	`void setTempList(ArrayList<Double[]> tempList)` <br>
$${\color{blue}\text{This method sets tempList.}}$$
20.	`ArrayList<Double[]> getUniversitiesCircle()`<br>
$${\color{blue}\text{This method returns universitiesCircle.}}$$
21.	`void setUniversitiesCircle(ArrayList<Double[]> universitiesCircle)` <br>
$${\color{blue}\text{This method sets universitiesCircle.}}$$
22.	`double getMIN_LAT()` <br>
$${\color{blue}\text{This method returns minimum latitude.}}$$
23.	`void setMIN_LAT(double mIN_LAT)` <br>
$${\color{blue}\text{This method sets minimum latitude.}}$$
24.	`double getMAX_LAT()` <br>
$${\color{blue}\text{This method returns maximum latitude.}}$$}}$$
25.	`void setMAX_LAT(double mAX_LAT)`<br>
$${\color{blue}\text{This method sets maximum latitude.}}$$
26.	`double getMIN_LONG()` <br>
$${\color{blue}\text{This method returns minimum longitude.}}$$
27.	`void setMIN_LONG(double mIN_LONG)` <br>
$${\color{blue}\text{This method sets minimum longitude.}}$$
28.	`double getMAX_LONG()` <br>
$${\color{blue}\text{This method returns maximum longitude.}}$$
29.	`void setMAX_LONG(double mAX_LONG)` <br>
$${\color{blue}\text{This method sets maximum longitude.}}$$
30.	`boolean isUniversitiesYet()` <br>
$${\color{blue}\text{This method returns universitiesYet.}}$$
$${\color{red}\text{We need to find the role of the parameter universitiesYet.}}$$
31.	`void setUniversitiesYet(boolean universitiesYet)` <br>
$${\color{blue}\text{This method returns universitiesYet.}}$$
32.	`boolean isUniversitiesLinked()` <br>
$${\color{blue}\text{This method returns Boolean value regarding universities linked.}}$$
33.	`void setUniversitiesLinked(boolean universitiesLinked)` <br>
$${\color{blue}\text{This method sets Boolean value regarding universities linked.}}$$
34.	`boolean isMovingMobileDevices()` <br>
$${\color{blue}\text{This method returns Boolean value regarding moving condition of mobile devices.}}$$
35.	`void setMovingMobileDevices(boolean movingMobileDevices)` <br>
$${\color{blue}\text{This method sets Boolean value regarding moving condition of mobile devices.}}$$
36.	`File getXmlFile()` <br>
$${\color{blue}\text{This method returns xmlFile.}}$$
37.	`void setXmlFile(File xmlFile)` <br>
$${\color{blue}\text{This method sets xmlFile.}}$$
38.	`FileWriter getXmlFW()` <br>
$${\color{blue}\text{This method returns xmlFileWriter.}}$$
39.	`void setXmlFW(FileWriter xmlFW)` <br>
$${\color{blue}\text{This method sets xmlFileWriter.}}$$
40.	`BufferedWriter getXmlBR()` <br>
$${\color{blue}\text{This method returns buffered writer.}}$$
41.	`void setXmlBR(BufferedWriter xmlBR)` <br>
$${\color{blue}\text{This method sets buffered writer.}}$$
42.	`void setInputType(String inputType)` <br>
$${\color{blue}\text{This method sets inputType.}}$$
$${\color{red}\text{We need to find the role of the parameter inputType.}}$$