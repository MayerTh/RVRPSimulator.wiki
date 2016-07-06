There are currently two simulation network elements which are implementing the interface for network elements: `IVRPSimulationModelNewtorkElements`. With the help of these elements (`IWay` and `INode`) an underlying routing network can be build. The `INode` holds a location and a list of `IWay`. An `IWay` defines a **source** and a **target** from type `INode`, a **maximum driving speed**, a `IDistanceFunction`, and a `ITimeFunction`.

`IDistanceFunction` is functional interfaces requiring the implementation of following method. 

    /**
     * Returns the distance between the two instances of {@link Location}.
     * 
     * @param location1
     * @param location2
     * @return
     */
     public Double getDistance(Location location1, Location location2);

RVRPSimulator provides `Euclidean2DDistanceFunction` which calculates the euclidean distance between the two given location as implementation of `IDistanceFunction`. `IDistanceFunction` is also a functional interface requiring the implementation of following method. 

     /**
     * Returns a travel time depending on following parameters:
     * 
     * @param source
     * @param destination
     * @param distanceFunction
     * @param maxWaySpeed
     * @param movable
     * @return
     */
     public Double getTravelTime(Location source, Location destination, IDistanceFunction distanceFunction, 
          Double maxWaySpeed, IVRPSimulationModelStructureElementWithStorageMovable movable, IClock clock);