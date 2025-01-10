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

## Key methods
buildCoords(): 
    Maps the coordinates of nodes to their locations and populates coordMap and coords.

`buildDist()`: 
    Calculates the Euclidean or geographical distance between each node and the reference location, populating distMap and distances.

buildLatencyMap(): 
    Calculates the latency between the reference location and nodes, creating a mapping in latencyMap.

countSort() & radixSort(): 
    Implements the Radix Sort algorithm on the distances stored in arrgs.

getList(): 
    Retrieves the sorted list of nodes based on distance.

getSortedNodesListByLatency(): 
    Retrieves the sorted list of nodes based on latency, ensuring the entries are accessed in order of increasing latency.

## Public methods
sortNodes(): 
    Orchestrates the distance-based sorting process by invoking buildCoords(), buildDist(), and radixSort().
sortNodesByLatency(): 
    Orchestrates the latency-based sorting process by invoking buildCoords() and buildLatencyMap().

## Summary
This class is designed for applications in edge and fog computing environments, where sorting nodes by proximity (distance or latency) is essential for optimizing resource allocation. It encapsulates the logic for distance and latency calculation, mapping, and sorting while providing flexibility to handle both criteria independently.


