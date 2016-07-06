There are currently two simulation network elements which are implementing the interface for network elements: `IVRPSimulationModelNewtorkElements`. With the help of these elements (`IWay` and `INode`) an underlying routing network can be build. The `INode` holds a location and a list of `IWay`. An `IWay` defines a **source** and a **target** from type `INode`, a **maximum driving speed**, a `IDistanceFunction`, and a `ITimeFunction`.

`IDistanceFunction` and `ITimeFunction` functional interfaces. 

`/**
	 * Returns the distance between the two instances of {@link Location}.
	 * 
	 * @param location1
	 * @param location2
	 * @return
	 */
	public Double getDistance(Location location1, Location location2); `