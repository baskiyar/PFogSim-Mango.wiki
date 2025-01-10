$${\color{blue}\text{No nodes.xml and links.xml files are found but there are two files node\\_test.xml and links\\_test.xml. This needs to be investigated.}}$$<br>
$${\color{blue}\text{The files node\\_test.xml and links\\_test.xml are created when pFogSim is run by DataInterpreter.java }}$$<br>
$${\color{blue}\text{through the method readFile(). These 2 files are generated using the data in csv files.}}$$<br>
$${\color{blue}\text{The file node\\_test.xml contains the information about edge devices and the file links\\_test.xml contains the }}$$<br>
$${\color{blue}\text{information about left and right linkage of each node. Let us look at these 2 files closely.}}$$<br>

$${\color{blue}\text{node\\_test.xml:}}$$<br>
&lt;datacenter arch="Cloud" os="Linux" vmm="Xen"&gt;<br>
    &ensp;&lt;costPerBw&gt;2.4007811311696707E-6&lt;/costPerBw&gt;<br>
    &ensp;&lt;costPerSec&gt;0.00659722 &lt;/costPerSec&gt;<br>
    &ensp;&lt;costPerMem&gt;0.05&lt;/costPerMem&gt;<br>
    &ensp;&lt;costPerStorage&gt;0.1&lt;/costPerStorage&gt;<br>
    &ensp;&lt;location&gt;<br>
       &ensp;&ensp;&lt;x_pos&gt;-95.8638667&lt;/x_pos&gt;<br>
       &ensp;&ensp;&lt;y_pos&gt;41.2215833&lt;/y_pos&gt;<br>
       &ensp;&ensp;&lt;altitude&gt;0&lt;/altitude&gt;<br>
       &ensp;&ensp;&lt;level&gt;7&lt;/level&gt;<br>
       &ensp;&ensp;&lt;wlan_id&gt;0&lt;/wlan_id&gt;<br>
       &ensp;&ensp;&lt;wap&gt;true&lt;/wap&gt;<br>
       &ensp;&ensp;&lt;moving&gt;false&lt;/moving&gt;<br>
       &ensp;&ensp;&lt;bandwidth&gt;104857600&lt;/bandwidth&gt;<br>
       &ensp;&ensp;&lt;dx&gt;0&lt;/dx&gt;<br>
       &ensp;&ensp;&lt;dy&gt;0&lt;/dy&gt;<br>
    &ensp;&lt;/location&gt;<br>
    &ensp;&lt;host&gt;<br>
       &ensp;&ensp;&lt;core&gt;28672&lt;/core&gt;<br>
       &ensp;&ensp;&lt;mips&gt;13056000&lt;/mips&gt;<br>
       &ensp;&ensp;&lt;ram>164926744166400&lt;/ram&gt;<br>
       &ensp;&ensp;&lt;storage&gt;1046898278400&lt;/storage&gt;<br>
       &ensp;&ensp;&lt;VM vmm="Xen"&gt;<br>
          &ensp;&ensp;&ensp;&lt;core&gt;28672&lt;/core&gt;<br>
          &ensp;&ensp;&ensp;&lt;mips&gt;13056000&lt;/mips&gt;<br>
          &ensp;&ensp;&ensp;&lt;ram&gt;164926744166400&lt;/ram&gt;<br>
          &ensp;&ensp;&ensp;&lt;storage&gt;1046898278400&lt;/storage&gt;<br>
       &ensp;&ensp;&lt;/VM&gt;<br>
    &ensp;&lt;/host&gt;<br>
&lt;/datacenter&gt;<br>

 $${\color{blue}\text{Here a typical data center is displayed with various parameters and values. The parameters are architecture, OS, VMM, }}$$<br>
 $${\color{blue}\text{costPerBW, costPerSec, costPerMem, costPerStorage, location, and host. Location has x\\_pos, y\\_pos, altitude, level, }}$$<br>
 $${\color{blue}\text{wlan\\_id, wap, moving, bandwidth, dx, and dy. Host has core, mips, ram, storage, and VM. VM has core, mips, ram, and storage.}}$$<br>

 $${\color{blue}\text{links\\_test.xml:}}$$<br>
`<link>`<br>
       &ensp;`<name>L0.0_1.0</name>`<br>
       &ensp;`<left>`<br>
          &ensp;&ensp;`<x_pos>-87.631631</x_pos>`<br>
          &ensp;&ensp;`<y_pos>41.88386</y_pos>`<br>
       &ensp;`</left>`<br>
       &ensp;`<right>`<br>
          &ensp;&ensp;`<x_pos>-95.8638667</x_pos>`<br>
          &ensp;&ensp;`<y_pos>41.2215833</y_pos>`<br>
       &ensp;`</right>`<br>
       &ensp;`<left_latency>0.5</left_latency>`<br>
       &ensp;`<right_latency>0.5</right_latency>`<br>
 `</link>`

 $${\color{blue}\text{Here a typical link is shown. It has name, left link, right link, left latency, and right latency. Left and Right show }}$$<br>
 $${\color{blue}\text{x\\_pos and y\\_pos. Left and right latencies show latencies for left and right links respectively.}}$$<br>

 $${\color{blue}\text{These files are created in the beginning and used in simulation. These files may change whenever a new simulation is started.}}$$


 
