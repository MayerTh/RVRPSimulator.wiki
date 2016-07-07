After building the maven project vrpsim-parent with the [maven goal] (https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html) `install`, all sources are build and pushed in the local maven repository so that we can use the artifacts for our first simple example project. 

## Setup our project

So lets create a new maven prject and add the dependencies to RVRPSimulator in the POM as follows.
```xml
    <dependency>
        <groupId>de.terministic</groupId>
        <artifactId>vrpsim-core</artifactId>
        <version>0.0.1</version>
    </dependency>
    <dependency>
        <groupId>de.terministic</groupId>
        <artifactId>vrpsim-visualization</artifactId>
        <version>0.0.1</version>
    </dependency>
```
Since we would like to run our simulation with the visualization, but dont need any utilities like random structure or network generators, we are including only the core and the visualization. If you are using eclipse, your setup should look like in following figure.

![eclipse setup] (https://github.com/MayerTh/RVRPSimulator/blob/master/vrpsim-examples/example/01.setup.PNG)

## Main method

Lets create the class ´SimpleExample´ in the package `rvrpsimulator.simple.example`. The created class has to extend the class `vrpsim.visualization.Visualisation` and has to implement the standard java entry point method `public static void main(String[] args)`. Since the class `Visualisation` extends the class `Application` from package `javafx.application` we can first try to simply call the method `void launch(String[] args)` from class `Application`, which is the standard entry point for every [JavaFx] (http://docs.oracle.com/javase/8/javafx/get-started-tutorial/hello_world.htm) application. So we code as follows and run our project as Java Application.

![first launch] (https://github.com/MayerTh/RVRPSimulator/blob/master/vrpsim-examples/example/02.first_launch.PNG)

As you can see after running the application, nothing actually happened, except that you get a friendly reminder, that you have to initialize the Visualization with the `MainProgram`, the `VRPSimulationModel` and a simulation end time from type `ITime` (also in the log file). 

    vrpsim.visualization.Visualisation has to be initialized by calling void 
       init(MainProgramm mainProgram, VRPSimulationModel simulationModel, ITime simulationEndTime).

The `MainProgram`, which represents the simulator engine, and the simulation end time are easy. We can just write the following:
```java
    MainProgramm mainProgram = new MainProgramm();
    IClock clock = mainProgram.getSimulationClock();
    ITime simulationEndTime = clock.getCurrentSimulationTime().createTimeFrom(1000.0);
```
**Note**, that the `MainProgram` is holding the simulation clock. The RVRPSimulator implementation is following the simulation component concept from [Law & Kelton] (https://www.amazon.de/Simulation-Modeling-Analysis-Averill-Law/dp/0071255192). The simulation end time from type `ITime`, we can generate with the current simulation time and a simple double value. In gerneral the unit of the time is not important, it can be minutes or hours or even days, months, years. The important part is, that we use the same unit during the whole simulation model generating process. 

The creation of the `VRPSimulationModel` is a bit more difficult, we have to define the network, the VRP structure, means all vehicles, customers, depots, and so on. And finally we also have to define the behaviour of the structure elements. So lets create a new class named `SimpleModelGenerator` and add the following public method.
```java
    public VRPSimulationModel getSimulationModel() {
        return null;
    }
```
In our main method we add the code for instantiating the new class `VRPSimulationModel`, we initialize and launch the visualization. We are done with the source code from the main method already. The code should now look like following:
```java
    public static void main(String[] args) {
       
        // Creating the main program, the simulation end time from a double value and the
        // model with our helper class.
        MainProgramm mainProgram = new MainProgramm();
        IClock clock = mainProgram.getSimulationClock();
        ITime simulationEndTime = clock.getCurrentSimulationTime().createTimeFrom(1000.0);
        VRPSimulationModel model = new SimpleModelGenerator().getSimulationModel();

        // Initialize the visualization.
        init(mainProgram, model, simulationEndTime);
        // Launch the visualization.
        launch(args);
		
    }
```
## The simulation model
As mentioned, the creation of the VRPSimulationModel is a bit more difficult, we have to define the network, the VRP structure, means all vehicles, customers, depots, and so on. And finally we also have to define the behaviour of the structure elements. So lets start with defining the network. Following figure shows the network we would like to create. **Note** that we will create direct ways between all five nodes. 

![first launch] (https://github.com/MayerTh/RVRPSimulator/blob/master/vrpsim-examples/example/03.network.png)

The vehicle routing problem network is represented with the class `Network`, which has the following constructor.
```java
    public Network(final List<INode> nodes, final List<IWay> ways) { ... }
```
So for the network representation we only have to create a list of `INode` and a list of `IWay`. **Note**, that we will use the standard implementations of these interfaces, which are `DefaultNode` and `DefaultWay`. The constructor of a `DefaultNode` only requires parameters from type `VRPSimulationModelElementParameters`, which every simultion model elements needs and a location. So lets create nodes like follows:
```java
    // Creating the parameters with an id and a priority.
    VRPSimulationModelElementParameters parameters1 = new VRPSimulationModelElementParameters("Node1", 1);
    // Creating the node, the z coordinate of the location is 0.
    INode node1 = new DefaultNode(parameters1, new Location(10, 50, 0));
```
The constructor of `DeafultWay` requires a few more parameters. Beside others we have to define a time and a distance function. RVRPSimulator provides also default implementations for these function. See the section [Network elements] (https://github.com/MayerTh/RVRPSimulator/wiki/Network-elements) to get a closer look at what possibilities these functions are offering. So lets create ways like this:
```java
    VRPSimulationModelElementParameters para = new VRPSimulationModelElementParameters(wayCounter++ + "", 1);
    ITimeFunction travelTimeFunction = new LinearMotionTravelTimeFunction();
    IDistanceFunction distanceFunction = new Euclidean2DDistanceFunction();
    double maxSpeed = 50.0;
    INode source = node_1;
    INode target = node_2;
    IWay way = new DefaultWay(para, travelTimeFunction, source, target, distanceFunction, maxSpeed);
```
**NOTE**, that `maxSpeed` is a physical value which unit is depending on a time and a distance. It is in your responsibility, to model conistent units through the whole simulation model (remember e.g. the simulation end time, the coordinates for the nodes and the distance function). For our example, the code for generating the complete network with all nodes and all ways looks like follows. **Note**, that I created the method  `getNetwork()` to generate the network within the class `SimpleModelGenerator`.
```java
    private Network getNetwork() {
        List<INode> nodes = new ArrayList<INode>();
        VRPSimulationModelElementParameters parameters1 = new VRPSimulationModelElementParameters("Node1", 1);
        INode node1 = new DefaultNode(parameters1, new Location(10, 50, 0));
	nodes.add(node1);

	VRPSimulationModelElementParameters parameters2 = new VRPSimulationModelElementParameters("Node2", 1);
	INode node2 = new DefaultNode(parameters2, new Location(50, 50, 0));
	nodes.add(node2);

	VRPSimulationModelElementParameters parameters3 = new VRPSimulationModelElementParameters("Node3", 1);
	INode node3 = new DefaultNode(parameters3, new Location(10, 10, 0));
	nodes.add(node3);

	VRPSimulationModelElementParameters parameters4 = new VRPSimulationModelElementParameters("Node4", 1);
	INode node4 = new DefaultNode(parameters4, new Location(50, 10, 0));
	nodes.add(node4);

	VRPSimulationModelElementParameters parameters5 = new VRPSimulationModelElementParameters("Node5", 1);
	INode node5 = new DefaultNode(parameters5, new Location(30, 30, 0));
	nodes.add(node5);

	List<IWay> ways = new ArrayList<IWay>();
	int wayCounter = 1;
	for (INode node_1 : nodes) {
		for (INode node_2 : nodes) {
			if (!node_1.equals(node_2)) {
				VRPSimulationModelElementParameters para = new VRPSimulationModelElementParameters(
							wayCounter++ + "", 1);
				ITimeFunction travelTimeFunction = new LinearMotionTravelTimeFunction();
				IDistanceFunction distanceFunction = new Euclidean2DDistanceFunction();
				double maxSpeed = 50.0;
				INode source = node_1;
				INode target = node_2;
				IWay way = new DefaultWay(para, travelTimeFunction, source, target, distanceFunction, maxSpeed);
				ways.add(way);
			}
		}
	}

	Network network = new Network(nodes, ways);
	return network;
}
```