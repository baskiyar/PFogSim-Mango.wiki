It’s a file mainApp.java with Class mainApp. It’s located in src > edu > boun.edgecloudsim > sample_application. It has the following functions/methods:
` Void main(String[] args)`
1.	`Public class mainApp { }` <br>
$${\color{blue}\text{Create public class for main app, All the sub-function and nested loops are in this public class. }}$$ 

2.	`Void main(String[] args){ }` <br>
$${\color{blue}\text{Create main function IO Exception, Public static void main () throws IOException. { }}}$$

3.	`Log disable ()` <br>
$${\color{blue}\text{Clean history log}}$$  

4.	`Simlogger enable print log ()` <br>
$${\color{blue}\text{ Enable output and file output for the application }}$$              

5.	`Int iteration number  = 0` <br>
$${\color{blue}\text{Create int variable for the list of the iteration n scenarios from 0,1, 2….n-1  }}$$

6.	`String configFile; String outputFolder; String outFolder2; String edgeDeviceFile; String applicationsFile; String linksFile` <br>
$${\color{blue}\text{Create parameter string for config file, output folder location, edge device file, application file ; network links file :By }}$$<br>$${\color{blue}\text{default, use links test.xml as the network links file.}}$$

7.	`If (args.length == 6) {} else` <br>
$${\color{blue}\text{Use if else statement to check and fall back to the default file path if there is argument is missing Verify if provide 6 parameters: config file, edge Devices File, application}}$$ <br>
$${\color{blue}\text{File, output Folder, iteration Number, output Folder2 for sim result collection, provided the default parameters location if there is missing provided parameters in else}}$$<br>$${\color{blue}\text{statement.}}$$

8.	`Sim setting get instance()` <br>
$${\color{blue}\text{Load sim setting from the configuration file.}}$$

9.	`if(SS.initialize(configFile, edgeDevicesFile, applicationsFile, linksFile) == false) { }` <br>
$${\color{blue}\text{use if statement to verify 4 parameters for sim setting: config File, edge Devices properties, applications definitions and network links.}}$$

10.	`Data interpreter initialize()` <br>
$${\color{blue}\text{Initialize data interpreter.}}$$

11.	`Data interpreter read file ()` <br>
$${\color{blue}\text{Read the file for initialize data interpreter.}}$$ 

12.	`Sim setting get file logging enable()` <br>
$${\color{blue}\text{Enable log for sim setting.}}$$

13.	`Sim logger enable file log()` <br>
$${\color{blue}\text{Enable logger for sim.}}$$

14.	`Sim utility clean output folder ()` <br>
$${\color{blue}\text{Clean the history output folder.}}$$

15.	`Set simulation space ()` <br>
$${\color{blue}\text{Initialize sim space.}}$$

16.	`Set max levels() ` <br>
$${\color{blue}\text{Initialize the maximum levels for data interpreter.}}$$

17.	`Set input type ()` <br>
$${\color{blue}\text{Initialize the input type for data interpreter.}}$$

18.	`Set mobile devices moving()` <br>
$${\color{blue}\text{ Initialize mobile device moving for sim.}}$$

19.	`Simple date format(“dd/MM/yyyy  HH:mm:ss”)` <br>
$${\color{blue}\text{Initialize the data format as dd/MM/yyyy  HH:mm:ss }}$$

20.	`Calendar get instance() get time()` <br>
   $${\color{blue}\text{ Initialize the start time form sim running. }}$$  

21.	`Sim logger()`<br>
$${\color{blue}\text{Start the timer for sim.}}$$

22.	`for(int iteMobileDevices=SS.getMinNumOfMobileDev(); iteMobileDevices<=SS.getMaxNumOfMobileDev(); iteMobileDevices+=SS.getMobileDevCounterSize()) { }` <br>
$${\color{blue}\text{Sim operation control: The nested loop of 3 loops, running the core loops for the simulation operation;Outer loop: Mobile devices manager:  handle mobile devices for}}$$<br>$${\color{blue}\text{movement pattern: Minimum number of mobile devices; Maximum number of mobile devices; counter size of mobile devices.}}$$

23.	`For ( int k=0; k<1; k++) { }` <br>
$${\color{blue}\text{ Middle loop: for different scenarios, Orchestrator with iteration int k}}$$

24.	`For (int i=0; i<1; i++) { }` <br>
$${\color{blue}\text{Inner loop: Orchestrator: schedule the tasks across edges and nodes for different iterations, orchestrator policy, iteration mobile devices and trace the event and flags for}}$$
<br>$${\color{blue}\text{the output log date collection purpose. This nested loop iterates the number of mobile devices at the outer loop, configure different scenarios at middle loop and run }}$$<br>
$${\color{blue}\text{scheduled tasks with orchestrator policies at inner loop.}}$$


25.	`Cloud sim init(num_user, calendar, trace_flag, 0.01)` <br>
$${\color{blue}\text{This function  to initialize sim’s core components: number of users, calendar, trace flag. }}$$ 

26.	`Sample Scenario Factory (MobileDevices, Sim time, orchestratorPolicy, simScenario)` <br>
$${\color{blue}\text{ Use sample scenario factory function to create a new simulation scenario with orchestrator policy, number of mobile devices.}}$$

27.	`SimManager(sampleFactory, MobileDevices, simScenario)` <br>
$${\color{blue}\text{Use sim manager function to execute the simulation by using the created simulation scenario.}}$$

