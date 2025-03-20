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
 $${\color{blue}\text{(a)	Using the edge\\_devices.xml, it extracts all the elements with the tag “datacenter” and adds them as Data Centers }}$$<br> 
$${\color{blue}\text{ in the local Data Center list.}}$$<br>
 $${\color{blue}\text{(b)	Using appropriate links xml file as data source, this method gets elements with xml tags “left” and “right”.}}$$<br>
 $${\color{blue}\text{For both of these, it extracts x\\_pos, y\\_pos, and altitude and add the three values to leftCoor and rightCoor.}}$$<br>
 $${\color{blue}\text{(c)	It creates a new link by usingleftCoor, rightCoor, left\\_lat (left latency), and right\\_lat (right latency).}}$$<br>
 $${\color{blue}\text{(d)	Network Topology is created using nodes and links for topography.}}$$<br>
 $${\color{blue}\text{(e)	It cleans the nodes that create invalid topology.}}$$<br>
 $${\color{blue}\text{(f)	Equal Share Bandwidth (ESB) model ESBModel is instantiated using network topology created in previous step.}}$$<br>
 $${\color{blue}\text{(g)	If HAFA architecture is used then a hierarchical cluster is created using nodes for topography and then, puddles }}$$<br>
 $${\color{blue}\text{are set using the cluster objects created.}}$$<br>
 $${\color{blue}\text{(h)	Method checkUniqueDC() is used to remove datacenters to ensure uniqueness.}}$$

7.	`void createVmList(int brokerID)` <br>
 $${\color{blue}\text{This method creates VM List for a given brokerID. For this exercise, edge\\_devices.xml file is used.}}$$<br>
 $${\color{blue}\text{VMs are obtained through xml tag VM and attribute vmm. Number of cores, MIPS, RAM, and storage are the elements of }}$$<br>
 $${\color{blue}\text{VM in the xml file. Bandwidth is obtained through location  element in node\\_test.xml using }}$$<br>
 $${\color{blue}\text{location of the datacenter element. There should be node.xml file but I didn’t find that. VM is created }}$$<br>
 $${\color{blue}\text{using these parameters and added to VM List. This is done for each VM Node in the VM Node list. The entire }}$$<br>
 $${\color{blue}\text{process is repeated for each host ID. Once everything is done, a message is printed on the console }}$$<br>
 $${\color{blue}\text{that “createVmList – completed”.}}$$ 

8.	`void terminateDatacenters()` <br>
 $${\color{blue}\text{This shuts down all the data centers one by one in a for loop.}}$$

9.	`double getAvgUtilization()` <br>
 $${\color{blue}\text{This function returns the average utilization of CPU. Average is calculated as TotalUtilizationOfCPU/(Number of VMs).}}$$

10.	`Datacenter createDatacenter(int index, Element datacenterElement)` <br>
 $${\color{blue}\text{This method creates a data center using the datacenter element obtained from xml file. The characteristics of a }}$$<br>
 $${\color{blue}\text{data center include architecture, operating systems, virtual machines, hostList, time\\_zone, cost Per Sec, cost Per Mem, }}$$<br>
 $${\color{blue}\text{cost Per Storage, cost Per BW, VM Allocation Policy, and Storage List. SAN has not been used in pFogSim.}}$$

11.	`List<EdgeHost> createHosts(Element datacenterElement)` <br>
 $${\color{blue}\text{The creation of hosts using datacenter element involves several steps.}}$$<br>
 $${\color{blue}\text{a)	Create an empty host list.}}$$<br>
 $${\color{blue}\text{b)	Using datacenter element, obtain cost per BW and cost per sec. }}$$<br>
 $${\color{blue}\text{c)	Using datacenter element, obtain location and use the location to get location element.}}$$<br>
 $${\color{blue}\text{d)	Using location element, get int wlan\\_id, x\\_pos, y\\_pos, altitude, level, wap, moving, bw, dx, and dy.}}$$<br>
 $${\color{blue}\text{Initialize dx and dy with 0.0. If the host is moving, dx and dy may be non-zero.}}$$<br>
 $${\color{blue}\text{e)	A new node of the type NodeSim is created using appropriate values for moving or stationary host.}}$$<br>
 $${\color{blue}\text{BW is set for the new node created.}}$$<br>
 $${\color{blue}\text{f)	This new node is added to nodesForTopography.}}$$<br>
 $${\color{blue}\text{g)	Host Node list is obtained from the xml file using the tag name “host”.}}$$<br>
 $${\color{blue}\text{h)	Each host node is assigned number of cores, MIPS, RAM, storage, BW using the xml file.}}$$<br>
 $${\color{blue}\text{i)	All the hosts are added to the host list in a for loop.}}$$<br>
 $${\color{blue}\text{j)	Host list is returned.}}$$<br>

12.	`ArrayList<Puddle> makePuddles(FogHierCluster clusters)` <br>
 $${\color{blue}\text{Puddles are created using cluster members. Puddles are clusters. In the Puddle array, the first dimension }}$$<br>
 $${\color{blue}\text{refers to the level and the second dimension refers to the puddles in that layer. Steps involved are:}}$$<br>
 $${\color{blue}\text{a)	Assign hosts (cluster members) to Puddles (clusters).}}$$<br>
 $${\color{blue}\text{b)	For each fog layer in the system, get the collection of clusters configured for the fog layer.}}$$<br>
 $${\color{blue}\text{c)	Create an array of Puddles for this fog layer - to reflect the set of clusters configured.}}$$<br>
 $${\color{blue}\text{d)	Populate each Puddle of this layer with EdgeHosts (fog nodes) belonging to this layer.}}$$<br>
 $${\color{blue}\text{e)	Assign Parent relationships among Puddles belonging to adjacent fog layers.}}$$<br>
 $${\color{blue}\text{f)	Assign parent and children host nodes from connected parent/child puddles.}}$$<br>
 $${\color{blue}\text{g)	Track resources in Puddles.}}$$<br>
 $${\color{blue}\text{h)	Assign Child relationships among Puddles belonging to adjacent fog layers.}}$$<br>

13.	`ArrayList<EdgeHost> getCousins(Puddle pud, int reqFLevel, int deviceId)` <br>
 $${\color{blue}\text{Steps are:}}$$<br>
 $${\color{blue}\text{a)	Get requesting Puddle Id.}}$$<br>
 $${\color{blue}\text{b)	Initialize parentPudId - to identify the first iteration in while loop.}}$$<br>
 $${\color{blue}\text{c)	Move up the Puddle Tree to get the cousins' info.}}$$<br>
 $${\color{blue}\text{d)	Get parent puddle level.}}$$<br>
 $${\color{blue}\text{e)	HAFA organization should be a single-rooted tree, not a forest.}}$$<br>
 $${\color{blue}\text{f)	Get parent puddle.}}$$<br>
 $${\color{blue}\text{g)	Get parent's child puddles. Get sibling puddles only i.e. do not consider current puddle.}}$$<br>
 $${\color{blue}\text{h)	Process each element in cousinPuddles list.}}$$<br>
 $${\color{blue}\text{i)	Return cousinHosts list.}}$$<br>
14.	`Puddle findPuddleById(int fLevel, int pudId)` <br>
 $${\color{blue}\text{Identify the Puddle corresponding to the given Puddle Id and return the puddle, if found.}}$$

15.	`EdgeHost findNearestHostByLayer(int fLevel, Location loc)` <br>
 $${\color{blue}\text{This finds the nearest fog node belonging to given layer, from specified location.}}$$

16.	`EdgeHost findHostByLoc(Double x, Double y, Double z)` <br>
 $${\color{blue}\text{This finds a given host by location.}}$$<br>

17.	`EdgeHost findMovingHost(Double x, Double y, Double z)` <br>
 $${\color{blue}\text{This finds the host matches the given location and returns the same, if found. This function does }}$$<br>
 $${\color{blue}\text{not seem to take care of mobility of the Edge Host.}}$$<br>

18.	`EdgeHost findHostById(int id)` <br>
 $${\color{blue}\text{This finds a host by given id and returns the same, if found.}}$$<br>

19.	`EdgeHost findHostByWlanId(int id)` <br>
 $${\color{blue}\text{This finds Edge Host by its WLAN Id and returns the same, if found.}}$$<br>

20.	`void setHosts(List<EdgeHost> hosts)` <br>
 $${\color{blue}\text{This adds all the given hosts to hostlist.}}$$<br>

21.	`boolean checkUniqueDC()` <br>
 $${\color{blue}\text{This function ensures uniqueness of datacenter at the same fog level and same location.}}$$<br>
 $${\color{blue}\text{If there is any matching datacenter, it removes the same. This Boolean function always returns True.}}$$<br>

22.	`List<Datacenter> getLocalDatacenters()`<br>
 $${\color{blue}\text{This returns local datacenters.}}$$<br>

23.	`void setLocalDatacenters(List<Datacenter> localDatacenters)`<br>
 $${\color{blue}\text{Local datacenters of the object created from the class instantiation is set by this method.}}$$<br>

24.	`List<List<EdgeVM>> getVmList()` <br>
 $${\color{blue}\text{This returns the VM list.}}$$<br>

25.	`void setVmList(List<List<EdgeVM>> vmList)` <br>
 $${\color{blue}\text{VM list of the object created from the class instantiation is set by this method.}}$$<br>

26.	`List<EdgeHost> getHostList()` <br>
 $${\color{blue}\text{This returns the host list.}}$$<brG>

27.	`void setHostList(List<EdgeHost> hostList)` <br>
 $${\color{blue}\text{Host list of the object created from the class instantiation is set by this method.}}$$<br>

28.	`int getHostIdCounter()` <br>
 $${\color{blue}\text{This method returns the host Id counter.}}$$<br>

29.	`void setHostIdCounter(int hostIdCounter)` <br>
 $${\color{blue}\text{This method sets the host Id counter.}}$$

30.	`NetworkTopology getNetworkTopology()` <br>
 $${\color{blue}\text{This method returns the network topology.}}$$<br>

31.	`void setNetworkTopology(NetworkTopology networkTopology)` <br>
 $${\color{blue}\text{This method sets the network topology.}}$$<br>

32.	`List<NodeSim> getNodesForTopography()` <br>
 $${\color{blue}\text{This method returns the nodes used for topography. }}$$<br>

33.	`void setNodesForTopography(List<NodeSim> nodesForTopography)` <br>
 $${\color{blue}\text{This method sets the nodes for topography.}}$$<br>

34.	`List<Link> getLinksForTopography()` <br>
 $${\color{blue}\text{This method returns the links used for topography.}}$$<br>

35.	`void setLinksForTopography(List<Link> linksForTopography)` <br>
 $${\color{blue}\text{This method sets the links for topography.}}$$<br>

36.	`void setInstance(EdgeServerManager instance)` <br>
 $${\color{blue}\text{This method sets the instance of an Edge Server Manager object.}}$$<br>
