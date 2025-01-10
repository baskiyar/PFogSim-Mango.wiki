It’s a file EdgeServerManager.java with Class EdgeServerManager. It’s located in src > edu > boun.edgecloudsim > edge_server. It has the following functions/methods: 

1.	`EdgeServerManager()` <br>
 $${\color{blue}\text{This is a constructor with following assignments/initializations:}}$$<br>
 $${\color{blue}\text{localDatacenters=new ArrayList<Datacenter>();}}$$<br>
 $${\color{blue}\text{vmList = new ArrayList<List<EdgeVM>>();}}$$<br>
 $${\color{blue}\text{vmList.add(new ArrayList<EdgeVM>());}}$$<br>
 $${\color{blue}\text{hostIdCounter = 0;}}$$<br>
 $${\color{blue}\text{It creates empty local Data Centers, Virtual Machine List which is an array of list of Edge VMs, }}$$<br>
 $${\color{blue}\text{and hostIdCounter with value = 0 to keep track of number of hosts as simulation progresses.}}$$

2.	`EdgeServerManager getInstance()`<br>
 $${\color{blue}\text{This returns an instance of EdgeServerManager object.}}$$

3.	`List<List<EdgeVM>> getVMS()` <br>
 $${\color{blue}\text{This returns Virtual Machine List.}}$$

4.	`List<EdgeVM> getVmList(int hostId)` <br>
 $${\color{blue}\text{This returns Virtual Machine List associated with the given hostId.}}$$

5.	`List<Datacenter> getDatacenterList()` <br>
 $${\color{blue}\text{This returns the list of local Data Center List.}}

6.	`void startDatacenters()` <br>
 $${\color{blue}\text{This method carries out the following tasks:}}$$<br>
 $${\color{blue}\text{(a)	Using the edge_devices.xml, it extracts all the elements with the tag “datacenter” and adds them as Data Centers in the local Data Center list.}}$$<br>
 $${\color{blue}\text{(b)	Using appropriate links xml file as data source, this method gets elements with xml tags “left” and “right”. For both of these, it extracts x_pos, y_pos, and altitude and add the three values to leftCoor and rightCoor.}}$$<br>
 $${\color{blue}\text{(c)	It creates a new link by usingleftCoor, rightCoor, left_lat (left latency), and right_lat (right latency).}}$$<br>
 $${\color{blue}\text{(d)	Network Topology is created using nodes and links for topography.}}$$<br>
 $${\color{blue}\text{(e)	It cleans the nodes that create invalid topology.}}$$<br>
 $${\color{blue}\text{(f)	Equal Share Bandwidth (ESB) model ESBModel is instantiated using network topology created in previous step.}}$$<br>
 $${\color{blue}\text{(g)	If HAFA architecture is used then a hierarchical cluster is created using nodes for topography and then, puddles }}$$<br>
 $${\color{blue}\text{are set using the cluster objects created.}}$$<br>
 $${\color{blue}\text{(h)	Method checkUniqueDC() is used to remove datacenters to ensure uniqueness.}}$$

7.	`void createVmList(int brokerID)` <br>
 $${\color{blue}\text{This method creates VM List for a given brokerID. For this exercise, edge_devices.xml file is used.}}$$<br>
 $${\color{blue}\text{VMs are obtained through xml tag VM and attribute vmm. Number of cores, MIPS, RAM, and storage are the elements of }}$$<br>
 $${\color{blue}\text{VM in the xml file. Bandwidth is obtained through location  element in node_test.xml using }}$$<br>
 $${\color{blue}\text{location of the datacenter element. There should be node.xml file but I didn’t find that. VM is created }}$$<br>
 $${\color{blue}\text{using these parameters and added to VM List. This is done for each VM Node in the VM Node list. The entire }}$$<br>
 $${\color{blue}\text{process is repeated for each host ID. Once everything is done, a message is printed on the console that “createVmList – completed”.}}$$ 

8.	`void terminateDatacenters()` <br>
 $${\color{blue}\text{This shuts down all the data centers one by one in a for loop.}}$$

9.	`double getAvgUtilization()` <br>
 $${\color{blue}\text{This function returns the average utilization of CPU. Average is calculated as TotalUtilizationOfCPU/(Number of VMs).}}$$

10.	`Datacenter createDatacenter(int index, Element datacenterElement)` 
This method creates a data center using the datacenter element obtained from xml file. The characteristics of a data center include architecture, operating systems, virtual machines, hostList, time_zone, cost Per Sec, cost Per Mem, cost Per Storage, cost Per BW, VM Allocation Policy, and Storage List. SAN has not been used in pFogSim.

11.	`List<EdgeHost> createHosts(Element datacenterElement)` 
The creation of hosts using datacenter element involves several steps.
a)	Create an empty host list.
b)	Using datacenter element, obtain cost per BW and cost per sec. 
c)	Using datacenter element, obtain location and use the location to get location element.
d)	Using location element, get int wlan_id, x_pos, y_pos, altitude, level, wap, moving, bw, dx, and dy. Intialize dx and dy with 0.0. If the host is moving, dx and dy may be non-zero. 
e)	A new node of the type NodeSim is created using appropriate values for moving or stationary host. BW is set for the new node created.
f)	This new node is added to nodesForTopography.
g)	Host Node list is obtained from the xml file using the tag name “host”.
h)	Each host node is assigned number of cores, MIPS, RAM, storage, BW using the xml file.
i)	All the hosts are added to the host list in a for loop.
j)	Host list is returned.

12.	`ArrayList<Puddle> makePuddles(FogHierCluster clusters)` 
Puddles are created using cluster members. Puddles are clusters. In the Puddle array, the first dimension refers to the level and the second dimension refers to the puddles in that layer. Steps involved are:
a)	Assign hosts (cluster members) to Puddles (clusters).
b)	For each fog layer in the system, get the collection of clusters configured for the fog layer.
c)	Create an array of Puddles for this fog layer - to reflect the set of clusters configured.
d)	Populate each Puddle of this layer with EdgeHosts (fog nodes) belonging to this layer.
e)	Assign Parent relationships among Puddles belonging to adjacent fog layers.
f)	Assign parent and children host nodes from connected parent/child puddles.
g)	Track resources in Puddles.
h)	Assign Child relationships among Puddles belonging to adjacent fog layers.

13.	`ArrayList<EdgeHost> getCousins(Puddle pud, int reqFLevel, int deviceId)` 
Steps are:
a)	Get requesting Puddle Id.
b)	Initialize parentPudId - to identify the first iteration in while loop.
c)	Move up the Puddle Tree to get the cousins' info.
d)	Get parent puddle level.
e)	HAFA organization should be a single-rooted tree, not a forest.
f)	Get parent puddle.
g)	Get parent's child puddles. Get sibling puddles only i.e. do not consider current puddle.
h)	Process each element in cousinPuddles list.
i)	Return cousinHosts list.
14.	`Puddle findPuddleById(int fLevel, int pudId)` 
Identify the Puddle corresponding to the given Puddle Id and return the puddle, if found.

15.	`EdgeHost findNearestHostByLayer(int fLevel, Location loc)` 
This finds the nearest fog node belonging to given layer, from specified location.

16.	`EdgeHost findHostByLoc(Double x, Double y, Double z)` 
This finds a given host by location.

17.	`EdgeHost findMovingHost(Double x, Double y, Double z)` 
This finds the host matches the given location and returns the same, if found. This function does not seem to take care of mobility of the Edge Host.

18.	`EdgeHost findHostById(int id)` 
This finds a host by given id and returns the same, if found.

19.	`EdgeHost findHostByWlanId(int id)` 
This finds Edge Host by its WLAN Id and returns the same, if found.

20.	`void setHosts(List<EdgeHost> hosts)` 
This adds all the given hosts to hostlist.

21.	`boolean checkUniqueDC()` 
This function ensures uniqueness of datacenter at the same fog level and same location. If there is any matching datacenter, it removes the same. This Boolean function always returns True.

22.	`List<Datacenter> getLocalDatacenters()`
This returns local datacenters.

23.	`void setLocalDatacenters(List<Datacenter> localDatacenters)` 
Local datacenters of the object created from the class instantiation is set by this method.

24.	`List<List<EdgeVM>> getVmList()` 
This returns the VM list.

25.	`void setVmList(List<List<EdgeVM>> vmList)` 
VM list of the object created from the class instantiation is set by this method.

26.	`List<EdgeHost> getHostList()` 
This returns the host list.

27.	`void setHostList(List<EdgeHost> hostList)` 
Host list of the object created from the class instantiation is set by this method.

28.	`int getHostIdCounter()` 
This method returns the host Id counter.

29.	`void setHostIdCounter(int hostIdCounter)` 
This method sets the host Id counter.

30.	`NetworkTopology getNetworkTopology()` 
This method returns the network topology.

31.	`void setNetworkTopology(NetworkTopology networkTopology)` 
This method sets the network topology.

32.	`List<NodeSim> getNodesForTopography()` 
This method returns the nodes used for topography. 

33.	`void setNodesForTopography(List<NodeSim> nodesForTopography)` 
This method sets the nodes for topography.

34.	`List<Link> getLinksForTopography()` 
This method returns the links used for topography. 


35.	`void setLinksForTopography(List<Link> linksForTopography)` 
This method sets the links for topography.

36.	`void setInstance(EdgeServerManager instance)` 
This method sets the instance of an Edge Server Manager object.
