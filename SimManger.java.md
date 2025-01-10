# Class Overview:
The SimManager class serves as the central management entity for simulation operations in the EdgeCloudSim framework. It integrates various models and managers required for edge-cloud simulations. This class is designed as a singleton, ensuring that a single instance coordinates all simulation-related activities.

## Constants
numOfMobileDevice
    The number of mobile devices.
networkModel
    An instance of the network model that simulates network latency and bandwidth.
mobilityModel
    An instance of the model simulating dynamic changes in device locations.
edgeOrchestrator
    An instance managing task scheduling and virtual machine allocation strategies. 
edgeServerManager
    An instance managing edge servers, responsible for creating and managing VMs.
loadGeneratorModel
    An instance used to generate tasks for mobile devices.
mobileDeviceManager
    An instance managing mobile devices and their task lists.
networkTopology
    An instance managing the network topology structure.
wapIdList
    A list of wireless access point (WAP) IDs connected to mobile devices, used for dynamic connection detection.
instance
    The unique SimManager instance in the singleton pattern.
