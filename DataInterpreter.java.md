
<svg fill="none" viewBox="0 0 800 400" width="800" height="400" xmlns="http://www.w3.org/2000/svg">

  <foreignObject width="100%" height="100%">

    <div xmlns="http://www.w3.org/1999/xhtml">



  <span class="nt"><style></span>
    <span class="c">/* your CSS */</span>
  <span class="nt"></style></span>

  <span class="c"><!-- your HTML -->test</span>

<span class="nt"></div></span>



</foreignObject>

</svg>
<style>

.markdown-body h3 {

  color: blue;

  font-size: 2em;

}

</style>
<div style="h3">test</div>

It’s a file DataInterpreter.java with Class DataInterpreter. It’s located in src > edu > util. It has the following functions/methods: 
1.	double measure(double lat1, double lon1, double lat2, double lon2) 

$${\color{blue}\text{This function uses longitude and latitude of two given points and returns the distance between them in meter.}}$$
2.	double measure(double lat1, double lon1, double alt1, double lat2, double lon2, double alt2)
$${\color{blue}\text{This function uses longitude, latitude, and altitude of 2 points and returns the distance in meter.}}$$ <br>$${\color{red}\text{It is not mentioned that the returned value is distance in meter. From the code, it is clear that it uses}}$$<br> $${\color{red}\text{measure(double lat1, double lon1, double lat2, double lon2)  to get distance based on longitude and latitude and,}}$$<br> $${\color{red}\text{thereafter, it uses Pythagoras formula to incorporate altitude. It seems that altitudes must be provided in meter.}}$$
3.	void readFile() 
$${\color{blue}\text{This method reads these csv files: "Google\verb!\_Cloud\_DC.csv", "Chicago\_CityHall.csv", "Chicago\_Universities.csv", "Chicago\_Wards.csv", "Chicago\_Libraries.csv", "Chicago\_Connect.csv", "Chicago\_Schools.csv" as required and generates two xml files: node\_test.xml and links\_test.xml.
For links, this method also creates links to the nearest node that is one level higher. Left and right latencies are calculated by multiplying the distance between the points by 0.01.}}$$<br> $${\color{red}\text{No basis for using 0.01 has been provided.}}$$ 
5.	DataInterpreter() 
This is the constructor that carries out initialization and generation of 2 xml files as mentioned in readFile.
6.	double[] getSimulationSpace() 
This function returns minimum longitude, maximum longitude, minimum latitude, and maximum latitude as a tuple.
7.	int getMaxLevels() 
This function returns Maximum Level which is hard coded as 7 in this file.
8.	String getInputType()  
This function returns inputType which is declared as “gps” in this file.

9.	boolean areMobileDevicesMoving()
This function returns Boolean value about the mobility of mobile devices for the simulation.
10.	void initialize() 
In the comments for this method, we have –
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
*  19 - max power consumption of fog node (watt)
 In this method, following constants have been defined:
double tenGbRouterCost = 151.67/2692915200.0 * 100; // $/Mb numbers taken from cisco ASR 901 10G router at $151.67 per month
double oneGbRouterCost = 88.23/269291520.0 * 100; // $/Mb numbers taken from cisco ASR 901 1G router at $88.23 per month
double hundredGbRouterCost = 646.51/26929152000.0 * 100; // $/Mb numbers taken from cisco ASR 1013 100G router at $646.51 per month
The number in the denominator is unclear. If we consider 1 Gb router, maximum data transfer per month can be about 1000 * 60 * 60 * 24 * 30 Mb = 2,592,000,000 Mb, but the denominator has 269,291,520.

11.	int getMAX_LEVELS() 
This returns the MAX_LEVELS that has been assigned at the top in this java page.
12.	void setMAX_LEVELS(int mAX_LEVELS) 
This method sets the MAX_LEVELS.
13.	String[] getFiles() 
This returns files.
14.	void setFiles(String[] files) 
This method sets files.
15.	String[][] getNodeSpecs() 
This method returns nodeSpecs.
16.	void setNodeSpecs(String[][] nodeSpecs) 
This method sets nodeSpecs.
17.	static ArrayList<Double[]> getNodeList() 
This method returns nodeList.
18.	void setNodeList(ArrayList<Double[]> nodeList) 
This method sets nodeList.
19.	ArrayList<Double[]> getTempList() 
This method returns tempList.
20.	void setTempList(ArrayList<Double[]> tempList) 
This method sets tempList.
21.	ArrayList<Double[]> getUniversitiesCircle() 
This method returns universitiesCircle.
22.	void setUniversitiesCircle(ArrayList<Double[]> universitiesCircle) 
This method sets universitiesCircle.
23.	double getMIN_LAT() 
This method returns minimum latitude.
24.	void setMIN_LAT(double mIN_LAT) 
This method sets minimum latitude.
25.	double getMAX_LAT() 
This method returns maximum latitude.
26.	void setMAX_LAT(double mAX_LAT) 
This method sets maximum latitude.
27.	double getMIN_LONG() 
This method returns minimum longitude.
28.	void setMIN_LONG(double mIN_LONG) 
This method sets minimum longitude.
29.	double getMAX_LONG() 
This method returns maximum longitude.
30.	void setMAX_LONG(double mAX_LONG) 
This method sets maximum longitude.
31.	boolean isUniversitiesYet() 
This method returns universitiesYet.
The role of the parameter universitiesYet is unclear.
32.	void setUniversitiesYet(boolean universitiesYet) 
This method returns universitiesYet.
33.	boolean isUniversitiesLinked() 
This method returns Boolean value regarding universities linked.
34.	void setUniversitiesLinked(boolean universitiesLinked) 
This method sets Boolean value regarding universities linked.
35.	boolean isMovingMobileDevices() 
This method returns Boolean value regarding moving condition of mobile devices.
36.	void setMovingMobileDevices(boolean movingMobileDevices) 
This method sets Boolean value regarding moving condition of mobile devices.
37.	File getXmlFile() 
This method returns xmlFile.
38.	void setXmlFile(File xmlFile) 
This method sets xmlFile.
39.	FileWriter getXmlFW() 
This method returns xmlFileWriter.
40.	void setXmlFW(FileWriter xmlFW) 
This method sets xmlFileWriter.
41.	BufferedWriter getXmlBR() 
This method returns buffered writer.
42.	void setXmlBR(BufferedWriter xmlBR) 
This method sets buffered writer.
43.	void setInputType(String inputType) 
This method sets inputType.
The role of the parameter inputType is unclear
```