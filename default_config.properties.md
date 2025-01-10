
Many constants are defined in the file default_config.properties in the folder scripts/sample_application/config/default_config.properties

#default config file<br>
`simulation_time=30`<br>
$${\color{blue}\text{simulation\\_time should be at least 30 minutes.}}$$<br>
`warm_up_period=3` <br>
 $${\color{blue}\text{warm\\_up\\_period cannot be 0.}}$$<br>$${\color{blue}\text{warm\\_up\\_period is in minutes}}$$<br>
`vm_load_check_interval=0.1`<br>
$${\color{blue}\text{vm\\_load\\_check\\_interval is in minutes. This parameter determines how frequently log regarding VM load needs to be created.}}$$ 
<br>
`vm_location_check_interval=0.1`<br>
$${\color{blue}\text{vm\\_location\\_check\\_interval is in minutes. This parameter determines how frequently the location of a VM needs to be checked.}}$$ <br>
`file_log_enabled=true`<br>
`deep_file_log_enabled=true`<br>
`trace_enabled=false`<br>

`min_number_of_mobile_devices=100`<br>
`max_number_of_mobile_devices=600`<br>
`mobile_device_counter_size=100`<br>
`moving_devices=false`<br>
$${\color{blue}\text{Following line determines maximum MIPS capacity allowed to be used for each layer:}}$$<br>
`percentage_capacity = 1,1,1,1,1,1,1`<br>
$${\color{blue}\text{These are percentage capacities of 7 layers used in PFogSim.}}$$
<br>
`wan_propogation_delay=0.1`<br>
$${\color{blue}\text{wan\\_propogation\\_delay is in s.}}$$
<br>
`lan_internal_delay=0.005`<br>
$${\color{blue}\text{lan\\_internal\\_delay is in s.}}$$
<br>
`wlan_bandwidth=200`<br>
$${\color{blue}\text{wlan\\_bandwidth is in Mbps.}}$$
<br>
`wan_bandwidth=15`<br>
$${\color{blue}\text{wan\\_bandwidth is in Mbps.}}$$
<br>
`gsm_bandwidth=10`<br>
$${\color{blue}\text{gsm\\_bandwidth is in Mbps.}}$$
<br>
`mips_for_cloud=20000`<br>
$${\color{blue}\text{mips\\_for\\_cloud must be an integer.}}$$ $${\color{red}\text{There is no explanation for using 20000 for this parameter.}}$$

#use ',' for multiple values<br>
`orchestrator_policies=NEXT_FIT`<br>
$${\color{blue}\text{There are 5 orchestration policies (RANDOM\\_FIT, WORST\\_FIT, FIRST\\_FIT, BEST\\_FIT, NEXT\\_FIT) implemented in the program. These can be}}$$<br>$${\color{blue}\text{seen in the file edu/boun/edgecloudsim/edge\\_orchestrator/BasicEdgeOrchestrator.java. These are in the context of VMs.}}$$<br> $${\color{blue}\text{These deal with how VMs are selected for a given task on the basis of required/target capacity. In case of RANDOM\\_FIT, one of VMs out of the}}$$<br> $${\color{blue}\text{VM array is selected. Based on the task’s CPU requirement and predicted VM utilization, required capacity is computed. Target VM}}$$<br> $${\color{blue}\text{capacity, in case of random fit, is computed as 100% - CPU utilization percentage of randomly selected VM out of the array of VMs.}}$$<br>
$${\color{red}\text{It seems that NEXT\\_FIT was used for pFogSim paper. It is unclear why NEXT\\_FIT was used and why not others.}}$$

#use ',' for multiple values<br>

`simulation_scenarios=HAFA_ORCHESTRATOR,CENTRALIZED_ORCHESTRATOR,LOCAL_ONLY,CLOUD_ONLY,EDGE_BY_LATENCY,EDGE_BY_DISTANCE,FIXED_NODE,SELECTED_LEVELS,SELECTED_NODES`<br>
$${\color{blue}\text{These are different scenarios used for simulation of pFogSim.}}$$
<br>
mean waiting time in seconds<br>
`attractiveness_L1_mean_waiting_time=500`<br>
`attractiveness_L2_mean_waiting_time=300`<br>
`attractiveness_L3_mean_waiting_time=120`<br>
$${\color{blue}\text{These values are used to assign values for place1\\_mean\\_waiting\\_time, place2\\_mean\\_waiting\\_time, and place3\\_mean\\_waiting\\_time.}}$$ $${\color{red}\text{After such assignments, these values do not appear to have been used in pFogSim.}}$$<br>
Qian added for selected nodes<br>
`selected_nodes=120,531,875,923,46`<br>
$${\color{blue}\text{Selected nodes may be used for different orchestrator.}}$$ $${\color{red}\text{It is unclear how these nodes were selected.}}$$<br>
Qian added for selected level {1..MAX_LEVELS}<br>
`selected_levels=2,3`<br>
$${\color{blue}\text{Selected levels may be used for different orchestrator.}}$$ $${\color{red}\text{It is unclear how these levels were selected.}}$$<br>
Set random seed for predictable results, if blank or non-integer values are used the seed will be set randomly.<br>
`random_seed = 123`<br>
$${\color{blue}\text{Random seed is used to generate same result on each run.}}$$ $${\color{red}\text{ Instead of using a fixed random seed, random seed should have been used.}}$$<br>


`Producer_Consumer_Separation = true`<br>
$${\color{blue}\text{The parameter Producer\\_Consumer\\_Separation specifies whether producers and consumers are separate or not.}}$$ $${\color{red}\text{It is unclear what role this parameter plays.}}$$

$${\color{blue}\text{The following parameters specify whether the fognodes at the specified level is moving or not.}}$$
`moving_cloud = false`<br>
`moving_city_hall = false`<br>
`moving_university = false`<br>
`moving_ward = false`<br>
`moving_library = false`<br>
`moving_community_center = false`<br>
`moving_school = false`<br>
$${\color{blue}\text{The values set the mobility status of fog nodes.}}$$
<br>
#Externalized nodeSpecs
The following values are for different architectures such as Cloud, City Hall, University etc. The trailing numbers represent the following values for all the architectures as below:
*   0 - architecture<br>
*   1 - operating systems<br>
*   2 - virtual machine manager<br>
*   3 - cost per Bandwidth<br>
*   4 - cost per second<br>
*   5 - cost per memory -- we don't actually use this<br> 
*   6 - cost per storage -- we don't actually use this<br> 
*   7 - is node a wifi access point<br>
*   8 - is fog node moving<br>
*   9 - number of cores for the machine<br>
*  10 - million instructions per second (mips)<br>
*  11 - ram<br>
*  12 - storage
*  13 - bandwidth - Kbps
*  14 - idle power consumption of router (watt)<br>
*  15 - energy for downloads (nJ/bit)<br>
*  16 - energy for uploads (nJ/bit)<br>. IF DOWNLOAD AND UPLOAD nJ/bit BECOME DIFFERENT FOR ANY LAYER, CHANGE getDownloadEnergy in EnergyModel.java
*  17 - max power consumption of router (watt)<br>
*  18 - idle power consumption of fog node (watt)<br>
*  19 - max power consumption of fog node (watt)<br>

How such values were determined do not seem to have been explained. In many cases, units are unclear.

`nodeSpecs_1_0 = Cloud`
`nodeSpecs_1_1 = Linux`
`nodeSpecs_1_2 = Xen`
#nodeSpecs_1_3 = hundredGbRouterCost + 
`nodeSpecs_1_4 = 0.00659722 `
nodeSpecs_1_4 is 0.5* nodeSpecs_2_4. There is no explanation for using the factor of 0.5.
# Shaik modified to half of city center's cost (low cost due to scale). prev = 0.000014
`nodeSpecs_1_5 = 0.05`
It is mentioned that the cost per memory is not used. Hence, we can skip it.
`nodeSpecs_1_6 = 0.1`
It is mentioned that the cost per storage is not used. Hence, we can skip it.
`nodeSpecs_1_7 = true`
#nodeSpecs_1_8 = Boolean.toString(SimSettings.getInstance().isMOVING_CLOUD())
`nodeSpecs_1_9 = 28672`
# Shaik modified to 1/100th - prev = 2867200
#nodeSpecs_1_9 = 500
`nodeSpecs_1_10 = 13056000`
# Shaik modified to 1/100th (52224000) - prev = 4874240000 # same m/c as that as WARD
`nodeSpecs_1_11 = 164926744166400`
#nodeSpecs_1_11 = 1500
`nodeSpecs_1_12 = 1046898278400`
`nodeSpecs_1_13 = 104857600`
# Shaik modified to 1/100th - prev = 104857600 # Shaik fixed back to 100% value
`nodeSpecs_1_14 = 11000`
# Cameron and Matthew modified adding idle power (watt)
`nodeSpecs_1_15 = 12.6`
# Cameron and Matthew modified to add energy for downloads (nJ/bit)
`nodeSpecs_1_16 = 12.6`
# Cameron and Matthew modified to add energy for uploads (nJ/bit)
`nodeSpecs_1_17 = 12300`
# Cameron and Matthew modified to add max power consumption (watt)
`nodeSpecs_1_18 = 161.47`
# Cameron and Matthew modified adding idle power consumption (watt)
`nodeSpecs_1_19 = 275`
# Cameron and Matthew modified to add max power consumption (watt)

`nodeSpecs_2_0 = City Hall`
`nodeSpecs_2_1 = Linux`
`nodeSpecs_2_2 = Xen`
#nodeSpecs_2_3 = hundredGbRouterCost + 
nodeSpecs_2_4 = 0.01319444
# Shaik modified - prev = 0.037
nodeSpecs_2_5 = 0.05
It is mentioned that the cost per memory is not used. Hence, we can skip it.
nodeSpecs_2_6 = 0.1
It is mentioned that the cost per storage is not used. Hence, we can skip it.
nodeSpecs_2_7 = true
#nodeSpecs_2_8 = Boolean.toString(SimSettings.getInstance().isMOVING_CITY_HALL())
nodeSpecs_2_9 = 286
# Shaik modified to 1/100th - prev = 28672
#nodeSpecs_2_9 = 500
nodeSpecs_2_10 = 1305600
# Shaik modified to 1/100th (522240) - prev = 48742400 # same m/c as that as WARD
nodeSpecs_2_11 = 1649267441664
#nodeSpecs_2_11 = 1500
nodeSpecs_2_12 = 10468982784
nodeSpecs_2_13 = 104857600
# Shaik modified to 1/100th - prev = 104857600 # Shaik fixed back to 100% value
nodeSpecs_2_14 = 11000
# Cameron and Matthew modified adding idle power (watt)
nodeSpecs_2_15 = 12.6
# Cameron and Matthew modified to add energy for downloads (nJ/bit)
nodeSpecs_2_16 = 12.6
# Cameron and Matthew modified to add energy for uploads (nJ/bit)
nodeSpecs_2_17 = 12300
# Cameron and Matthew modified to add max power consumption (watt)
nodeSpecs_2_18 = 161.47
# Cameron and Matthew modified adding idle power consumption (watt)
nodeSpecs_2_19 = 275
# Cameron and Matthew modified to add max power consumption (watt)

nodeSpecs_3_0 = University
nodeSpecs_3_1 = Linux
nodeSpecs_3_2 = Xen
#nodeSpecs_3_3 = tenGbRouterCost + 
nodeSpecs_3_4 = 0.01319444
# Shaik modified - prev = 0.0093
nodeSpecs_3_5 = 0.05
It is mentioned that the cost per memory is not used. Hence, we can skip it.
nodeSpecs_3_6 = 0.1
It is mentioned that the cost per storage is not used. Hence, we can skip it.
nodeSpecs_3_7 = true
#nodeSpecs_3_8 = Boolean.toString(SimSettings.getInstance().isMOVING_UNIVERSITY())
nodeSpecs_3_9 = 71
# Shaik modified to 1/100th - prev = 7168
#nodeSpecs_3_9 = 500
nodeSpecs_3_10 = 816000
# Shaik modified to 1/100th (130560) - prev = 12185600 # same m/c as that as WARD
nodeSpecs_3_11 = 412316860416
#nodeSpecs_3_11 = 1500
nodeSpecs_3_12 = 2617245696
nodeSpecs_3_13 = 10485760
# Shaik modified to 1/100th - prev = 10485760 # Shaik fixed back to 100% value
nodeSpecs_3_14 = 4000
# Cameron and Matthew modified adding idle power (watt)
nodeSpecs_3_15 = 37
# Cameron and Matthew modified to add energy for downloads (nJ/bit)
nodeSpecs_3_16 = 37
# Cameron and Matthew modified to add energy for uploads (nJ/bit)
nodeSpecs_3_17 = 4550
# Cameron and Matthew modified to add max power consumption (watt)
nodeSpecs_3_18 = 161.47
# Cameron and Matthew modified adding idle power consumption (watt)
nodeSpecs_3_19 = 275
# Cameron and Matthew modified to add max power consumption (watt)

nodeSpecs_4_0 = Ward
nodeSpecs_4_1 = Linux
nodeSpecs_4_2 = Xen
#nodeSpecs_4_3 = tenGbRouterCost + 
nodeSpecs_4_4 = 0.01319444
# Shaik modified - prev = 0.0336
nodeSpecs_4_5 = 0.05
It is mentioned that the cost per memory is not used. Hence, we can skip it.
nodeSpecs_4_6 = 0.1
It is mentioned that the cost per storage is not used. Hence, we can skip it.
nodeSpecs_4_7 = true
#nodeSpecs_4_8 = Boolean.toString(SimSettings.getInstance().isMOVING_WARD())
nodeSpecs_4_9 = 7
# Shaik modified to 1/100th - prev = 768
nodeSpecs_4_10 = 544000
# Shaik modified to 1/100th - prev = 1305600
nodeSpecs_4_11 = 100663296
#nodeSpecs_4_11 = 1500
nodeSpecs_4_12 = 1677721600
nodeSpecs_4_13 = 10485760
# Shaik modified to 1/100th - prev = 10485760 # Shaik fixed back to 100% value
nodeSpecs_4_14 = 4000
# Cameron and Matthew modified adding idle power (watt)
nodeSpecs_4_15 = 37
# Cameron and Matthew modified to add energy for downloads (nJ/bit)
nodeSpecs_4_16 = 37
# Cameron and Matthew modified to add energy for uploads (nJ/bit)
nodeSpecs_4_17 = 4550
# Cameron and Matthew modified to add max power consumption (watt)
nodeSpecs_4_18 = 170.08
# Cameron and Matthew modified adding idle power consumption (watt)
nodeSpecs_4_19 = 524.48
# Cameron and Matthew modified to add max power consumption (watt)

nodeSpecs_5_0 = Library
nodeSpecs_5_1 = Linux
nodeSpecs_5_2 = Xen
#nodeSpecs_5_3 = tenGbRouterCost + 
nodeSpecs_5_4 = 0.01319444
# Shaik modified - prev = 0.00016
nodeSpecs_5_5 = 0.05
It is mentioned that the cost per memory is not used. Hence, we can skip it.
nodeSpecs_5_6 = 0.1
It is mentioned that the cost per storage is not used. Hence, we can skip it.
nodeSpecs_5_7 = true
#nodeSpecs_5_8 = Boolean.toString(SimSettings.getInstance().isMOVING_LIBRARY())
nodeSpecs_5_9 = 2
# Shaik modified to 1/100th - prev = 192
nodeSpecs_5_10 = 326400
# Shaik modified to 1/100th - prev = 326400
nodeSpecs_5_11 = 25165824
#nodeSpecs_5_11 = 1500
nodeSpecs_5_12 = 167772160
nodeSpecs_5_13 = 10485760
# Shaik modified to 1/100th - prev = 10485760 # Shaik fixed back to 100% value
nodeSpecs_5_14 = 4000
# Cameron and Matthew modified adding idle power (watt)
nodeSpecs_5_15 = 37
# Cameron and Matthew modified to add energy for downloads (nJ/bit)
nodeSpecs_5_16 = 37
# Cameron and Matthew modified to add energy for uploads (nJ/bit)
nodeSpecs_5_17 = 4550
# Cameron and Matthew modified to add max power consumption (watt)
nodeSpecs_5_18 = 170.08
# Cameron and Matthew modified adding idle power consumption (watt)
nodeSpecs_5_19 = 524.48
# Cameron and Matthew modified to add max power consumption (watt)

nodeSpecs_6_0 = Community Center
nodeSpecs_6_1 = Linux
nodeSpecs_6_2 = Xen
#nodeSpecs_6_3 = oneGbRouterCost + 
nodeSpecs_6_4 = 0.01319444
# Shaik modified - prev = 0.0012
nodeSpecs_6_5 = 0.05
It is mentioned that the cost per memory is not used. Hence, we can skip it.
nodeSpecs_6_6 = 0.1
It is mentioned that the cost per storage is not used. Hence, we can skip it.
nodeSpecs_6_7 = true
#nodeSpecs_6_8 = Boolean.toString(SimSettings.getInstance().isMOVING_COMMUNITY_CENTER())
nodeSpecs_6_9 = 1
# Shaik modified to 1/100th - prev = 128
nodeSpecs_6_10 = 217600
# Shaik modified to 1/100th - prev = 217600
nodeSpecs_6_11 = 16384
nodeSpecs_6_12 = 167772160
nodeSpecs_6_13 = 1048576
# Shaik modified to 1/100th - prev = 1048576 # Shaik fixed back to 100% value
nodeSpecs_6_14 = 1589
# Cameron and Matthew modified adding idle power (watt)
nodeSpecs_6_15 = 31.7
# Cameron and Matthew modified to add energy for downloads (nJ/bit)
nodeSpecs_6_16 = 31.7
# Cameron and Matthew modified to add energy for uploads (nJ/bit)
nodeSpecs_6_17 = 1766
# Cameron and Matthew modified to add max power consumption (watt)
nodeSpecs_6_18 = 71.5
# Cameron and Matthew modified adding idle power consumption (watt)
nodeSpecs_6_19 = 230.64
# Cameron and Matthew modified to add max power consumption (watt)

nodeSpecs_7_0 = School
nodeSpecs_7_1 = Linux
nodeSpecs_7_2 = Xen
#nodeSpecs_7_3 = oneGbRouterCost + 
nodeSpecs_7_4 = 0.01319444
# Shaik modified - prev = 0.0003
nodeSpecs_7_5 = 1
It is mentioned that the cost per memory is not used. Hence, we can skip it.
nodeSpecs_7_6 = 1
It is mentioned that the cost per storage is not used. Hence, we can skip it.
nodeSpecs_7_7 = true
#nodeSpecs_7_8 = Boolean.toString(SimSettings.getInstance().isMOVING_SCHOOL())
nodeSpecs_7_9 = 1
# Shaik modified to 1/100th - prev = 32
nodeSpecs_7_10 = 54400
# Shaik modified to 1/100th - prev = 54400
nodeSpecs_7_11 = 4096
nodeSpecs_7_12 = 41943040
nodeSpecs_7_13 = 1048576
# Shaik modified to 1/100th - prev = 1048576 # Shaik fixed back to 100% value
nodeSpecs_7_14 = 1589
# Cameron and Matthew modified adding idle power (watt)
nodeSpecs_7_15 = 31.7
# Cameron and Matthew modified to add energy for downloads (nJ/bit)
nodeSpecs_7_16 = 31.7
# Cameron and Matthew modified to add energy for uploads (nJ/bit)
nodeSpecs_7_17 = 1766
# Cameron and Matthew modified to add max power consumption (watt)
nodeSpecs_7_18 = 50.72
# Cameron and Matthew modified adding idle power consumption (watt)
nodeSpecs_7_19 = 197.22
# Cameron and Matthew modified to add max power consumption (watt)
