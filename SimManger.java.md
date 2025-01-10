# Class Overview:
The SimManager class serves as the central management entity for simulation operations in the EdgeCloudSim framework. It integrates various models and managers required for edge-cloud simulations. This class is designed as a singleton, ensuring that a single instance coordinates all simulation-related activities.

## Constants
1, numOfMobileDevice

    The number of mobile devices.

2, networkModel

    An instance of the network model that simulates network latency and bandwidth.

3, mobilityModel

    An instance of the model simulating dynamic changes in device locations.

4, edgeOrchestrator

    An instance managing task scheduling and virtual machine allocation strategies. 

5, edgeServerManager

    An instance managing edge servers, responsible for creating and managing VMs.

6, loadGeneratorModel

    An instance used to generate tasks for mobile devices.

7, mobileDeviceManager

    An instance managing mobile devices and their task lists.

8, networkTopology

    An instance managing the network topology structure.

9, wapIdList

    A list of wireless access point (WAP) IDs connected to mobile devices, used for dynamic connection detection.

10, instance

    The unique SimManager instance in the singleton pattern.


