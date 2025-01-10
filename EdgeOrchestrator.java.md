This is the parent class for all orchestrators implemented in pFogSim, including
* `HAFAOrchestrator`
* `CentralizedOrchestrator`
* `LocalOnlyOrchestrator`
* `CloudOnlyOrchestrator`
* `EdgeByLatencyOrchestrator`
* `EdgeByDistanceOrchestrator`
* `FixedNodeOrchestrator`
* `SelectedNodesOrchestrator`
* `SelectedLevelsOrchestrator`

1. **`public EdgeOrchestrator(String _policy, String _simScenario)`**

   Class constructor.

2. **`public abstract void initialize()`**

   Initializes the orchestrator. Must be implemented in each orchestrator.

3. **`public abstract void assignHost(MobileDevice mobile)`**

   Assigns an efficient fog node to host the application service for a given mobile device. Must be implemented in each orchestrator.
   
   Currently, it is only called right before the simulation starts for each mobile device.

4. **`protected static boolean goodHost(EdgeHost host, MobileDevice mb)`**

   Returns `true` if the host is capable of servicing the task, `false` otherwise.

5. **`public abstract int getDeviceToOffload(Task task)`**

   Returns the ID of the appropriate host for a given task, `-1` if not found. Must be implemented in each orchestrator.

6. **`public EdgeVM getVmToOffload(Task task)`**

   Returns the appropriate `EdgeVM` object to run the given task, `null` if not found. Must be implemented in each orchestrator.