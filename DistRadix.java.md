# ClassOverview
    The provided class, DistRadix, implements a Radix Sort algorithm for sorting nodes based on their distance or latency. It is used in the context of finding the closest nodes in a fog computing environment.

## Attributes 

input: 
    A list of EdgeHost objects to be sorted.

coordMap: 
    A mapping of node locations (Location) to their corresponding EdgeHost instances.

distMap: 
    A mapping of calculated distances (in kilometers) to node locations.

latencyMap: 
    A mapping of latencies to lists of node locations. This handles cases where multiple nodes have the same latency.

ref: 
    The reference location used as the origin for calculating distances and latencies.

coords: 
    A list of locations extracted from the nodes.

distances: 
    A list of distances (scaled to integers for sorting purposes).

