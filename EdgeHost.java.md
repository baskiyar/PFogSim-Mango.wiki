EdgeHost is a class that extends class Host and is in the file EdgeHost.java that is located in src > edu > boun.edgecloudsim > edge_server. There are 2 constructors for this class. The second constructor uses more parameters. It has the following functions/methods: 

1.	`void setPlace(Location _location)` <br>
$${\color{blue}\text{This method sets the location of the edge host.}}$$
2.	`Location getLocation()` <br>
$${\color{blue}\text{This method returns the location of the edge host.}}$$
3.	`int getLevel()` <br>
$${\color{blue}\text{This method returns the level of the edge host.}}$$
4.	`void setLevel(int _level)` <br>
$${\color{blue}\text{This method sets the level of the edge host.}}$$
5.	`double getCostPerBW()` <br>
$${\color{blue}\text{This method returns the cost of the edge host per unit bandwidth.}}$$
6.	`double getCostPerSec()` <br>
$${\color{blue}\text{This method returns the cost of the edge host per second.}}$$
7.	`void setPuddleId(int id)` <br>
$${\color{blue}\text{This method sets the Puddle ID of the edge host.}}$$
8.	`int getPuddleId()` <br>
$${\color{blue}\text{This method returns the Puddle ID of the edge host.}}$$
9.	`void setParent(EdgeHost _parent)` <br>
$${\color{blue}\text{This method sets the parent of the edge host.}}$$
10.	`EdgeHost getParent()` <br>
$${\color{blue}\text{This method returns the parent of the edge host.}}$$
11.	`void setChild(EdgeHost _child)` <br>
$${\color{blue}\text{This method sets the child of the edge host.}}$$
12.	`ArrayList<EdgeHost> getChildren()` <br>
$${\color{blue}\text{This method returns the children of the edge host.}}$$
13.	`boolean isBWAvailable(MobileDevice mb)`<br>
$${\color{blue}\text{This method checks if free Bandwidth is available for a given mobile device and returns a Boolean value.}}$$
14.	`void reserveBW(MobileDevice mb)` <br>
$${\color{blue}\text{This method reserves required bandwidth for a given mobile device.}}$$
15.	`boolean isMIPSCapacitySufficient(MobileDevice mb)` <br>
$${\color{blue}\text{This method checks if MIPS capacity of this host is sufficient to host the application for given mobile device and }}$$<br>$${\color{blue}\text{returns Boolean value accordingly.}}$$
16.	`boolean isMIPSAvailable(MobileDevice mb)` 
$${\color{blue}\text{This method checks if free MIPS is available for a given mobile device and returns Boolean value accordingly.}}$$
17.	`void reserveCPUResource(MobileDevice mb)` <br>
$${\color{blue}\text{This method reserves MIPS for given mobile device.}}$$
18.	`boolean isLatencySatisfactory(MobileDevice mb)` <br>
$${\color{blue}\text{This method checks if the latency is satisfactory for a given mobile device and returns Boolean value accordingly.}}$$
19.	`void  makeReservation(MobileDevice mb)` <br>
$${\color{blue}\text{This method reserves Bandwidth and CPU resources for a given mobile device.}}$$
20.	`ArrayList<MobileDevice> getCustomers()` <br>
$${\color{blue}\text{This method returns the list of mobile devices that are being services by the edge host.}}$$
21.	`void setCustomers(ArrayList<MobileDevice> customers)` <br>
$${\color{blue}\text{This method sets the list of mobile devices as the customers of the edge host.}}$$
22.	`boolean canHandle(MobileDevice mb)` <br>
$${\color{blue}\text{This method checks if free MIPS and Bandwidth are available for given mobile device and returns Boolean value accordingly.}}$$<br>
$${\color{blue}\text{Let us look at the code below:}}$$<br>
`if (!isMIPSAvailable(mb) || !isBWAvailable(mb)) {`
    `return false;`
`}`
`else {`
    `LinkedList<NodeSim> path = ((ESBModel)SimManager.getInstance().getNetworkModel()).findPath(this, mb);`
    `for (NodeSim node: path) {`
       `EdgeHost tempHost = SimManager.getInstance().getLocalServerManager().findHostByWlanId(node.getLocation().getServingWlanId());`
       `if (!tempHost.isBWAvailable(mb)) {`
          `return false;`
       `}`
    `}`
    `return true;`
`}`
$${\color{red}\text{If the edge host is deficient either in terms of Bandwidth availability or MIPS availability, this method returns false. The first }}$$ <br> $${\color{red}\text{concern is that if edge host has Bandwidth and MIPS, what is the point in checking further.  If both the conditions are met,}}$$ <br> $${\color{red}\text{LinkedList path is obtained on the basis of the network model. Thereafter, for each node, it is ensured that bandwidth }}$$ <br> $${\color{red}\text{is available otherwise false is returned. The second concern is as to why similar exercise is not done with respect to }}$$<br> $${\color{red}\text{MIPS availability.}}$$
23.	`double getReserveBW()` <br>
$${\color{blue}\text{This method returns the reserved bandwidth of the edge host.}}$$
24.	`void setReserveBW(double reserveBW)` <br>
$${\color{blue}\text{This method sets the reserved bandwidth of the edge host.}}$$
25.	`long getReserveMips()` <br>
$${\color{blue}\text{This method returns the reserved MIPS of the edge host.}}$$
26.	`void setReserveMips(long reserveMips)` <br>
$${\color{blue}\text{This method sets the reserved MIPS of the edge host.}}$$
27.	`void setLocation(Location location)` <br>
$${\color{blue}\text{This method sets the location of the edge host.}}$$
28.	`void setCostPerBW(double costPerBW)` <br>
$${\color{blue}\text{This method sets the cost of the edge host per unit bandwidth.}}$$
29.	`void setCostPerSec(double costPerSec)` <br>
$${\color{blue}\text{This method sets the cost of the edge host per second.}}$$
30.	`void setChildren(ArrayList<EdgeHost> children)` <br>
$${\color{blue}\text{This method sets the children of the edge host.}}$$
31.	`double getFnMipsUtilization()` <br>
$${\color{blue}\text{This method returns the MIPS utilization of the edge host by dividing reserved MIPS by total MIPS of the edge host}}$$ <br> $${\color{blue}\text{ and returns the percentage value.}}$$
32.	`double getFnNwUtilization()` <br>
$${\color{blue}\text{This method returns the Bandwidth utilization of the edge host by dividing reserved bandwidth by total bandwidth}}$$ <br> $${\color{blue}\text{ of the edge host and returns the percentage value.}}$$
