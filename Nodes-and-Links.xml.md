$${\color{blue}\text{No nodes.xml and links.xml files are found but there are two files node\\_test.xml and links\\_test.xml. This needs to be investigated.}}$$<br>
$${\color{blue}\text{The files node\\_test.xml and links\\_test.xml are created when pFogSim is run by DataInterpreter.java }}$$<br>
$${\color{blue}\text{through the method readFile(). These 2 files are generated using the data in csv files.}}$$<br>
$${\color{blue}\text{The file node\\_test.xml contains the information about edge devices and the file links\\_test.xml contains the }}$$<br>
$${\color{blue}\text{information about left and right linkage of each node. Let us look at these 2 files closely.}}$$<br>

<br>
 $${\color{blue}\text{Node\\_test.xml\\:}}$$<br>
&lt;datacenter arch="Cloud" os="Linux" vmm="Xen"&gt;<br>
    &ensp;&lt;costPerBw&gt;2.4007811311696707E-6&lt;/costPerBw&gt;<br>
    &ensp;&lt;costPerSec&gt;0.00659722 &lt;/costPerSec&gt;<br>
    `<costPerMem>0.05</costPerMem>`<br>
    `<costPerStorage>0.1</costPerStorage>`<br>
    `<location>`<br>
       `<x_pos>-95.8638667</x_pos>`<br>
       `<y_pos>41.2215833</y_pos>`<br>
       `<altitude>0</altitude>`<br>
       `<level>7</level>`<br>
       `<wlan_id>0</wlan_id>`<br>
       `<wap>true</wap>`<br>
       `<moving>false</moving>`<br>
       `<bandwidth>104857600</bandwidth>`<br>
       `<dx>0</dx>`<br>
       `<dy>0</dy>`<br>
    `</location>`<br>
    `<host>`<br>
       `<core>28672</core>`<br>
       `<mips>13056000</mips>`
       `<ram>164926744166400</ram>`
       `<storage>1046898278400</storage>`
       `<VM vmm="Xen">`
          `<core>28672</core>`
          `<mips>13056000</mips>`
          `<ram>164926744166400</ram>`
          `<storage>1046898278400</storage>`
       `</VM>`
    `</host>`
`</datacenter>`

<br>
 $${\color{blue}\text{Here a typical data center is displayed with various parameters and values. The parameters are architecture, OS, VMM, }}$$<br>
 $${\color{blue}\text{costPerBW, costPerSec, costPerMem, costPerStorage, location, and host. Location has x\\_pos, y\\_pos, altitude, level, }}$$<br>
 $${\color{blue}\text{wlan\\_id, wap, moving, bandwidth, dx, and dy. Host has core, mips, ram, storage, and VM. VM has core, mips, ram, and storage.}}$$<br>

<br>
 $${\color{blue}\text{Links_test.xml:}}$$<br>
`<link>`
       `<name>L0.0_1.0</name>`
       `<left>`
          `<x_pos>-87.631631</x_pos>`
          `<y_pos>41.88386</y_pos>`
       `</left>`
       `<right>`
          `<x_pos>-95.8638667</x_pos>`
          `<y_pos>41.2215833</y_pos>`
       `</right>`
       `<left_latency>0.5</left_latency>`
       `<right_latency>0.5</right_latency>`
 `</link>`

<br>
 $${\color{blue}\text{Here a typical link is shown. It has name, left link, right link, left latency, and right latency. Left and Right show }}$$<br>
 $${\color{blue}\text{x\\_pos and y\\_pos. Left and right latencies show latencies for left and right links respectively.}}$$<br>

<br>
 $${\color{blue}\text{These files are created in the beginning and used in simulation. These files may change whenever a new simulation is started.}}$$


 
