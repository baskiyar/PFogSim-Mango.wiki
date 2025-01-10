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

## KeyFeatures
Integration of Models:

    The class incorporates network models, mobility models, load generation models, and edge orchestrators to simulate realistic edge computing scenarios.

Simulation Initialization:

    The constructor initializes essential components like workload generation, network models, and physical servers (fog nodes) while configuring the simulation's environment.

Task Management:

    Supports creating and scheduling tasks to mobile devices for execution during the simulation.

Orchestration and Resource Allocation:

    Coordinates the assignment of tasks and resource placement through the Edge Orchestrator and Edge Server Manager.

Lifecycle Management:

    The class manages the simulation's lifecycle, including initialization, periodic updates, and termination.

Simulation Metrics Logging:

    Logs resource utilization and system performance metrics for later analysis.

Event Processing:

    Implements event-driven mechanisms to handle simulation-specific tasks such as task creation, VM checks, and progress tracking.

Defines several constants (CREATE_TASK, CHECK_ALL_VM, GET_LOAD_LOG, etc.) for managing simulation events.

## Workflow:

    The simulation begins by initializing components, starting the CloudSim simulation engine, and managing the execution of tasks. Periodic updates ensure the accuracy of device mobility and network topology changes.

## Unique Aspects:

    The class handles migration of tasks between wireless access points as mobile devices move, ensuring a dynamic simulation environment.




