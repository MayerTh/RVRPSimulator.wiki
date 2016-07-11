We will be model now behaviour for our model defined within the [simple example] (https://github.com/MayerTh/RVRPSimulator/wiki/Simple-example). RVRPSimulator manages behaviour with the help of the model element `SolutionManager`. This manager organizes a static (`IStaticBehaviourProvider`) and a dynamic (`IDynamicBehaviourProvider`) behaviour provider. The static provider is mandatory and needed for instantiation. Since **RVRPSimulator is not an VRP solving framework** like for example [jsprit] (https://github.com/graphhopper/jsprit), RVRPSimulator is *currently* not providing any implementation of static or dynamic behaviour providers. 
Before we will implement our own static behaviour provider, let's discuss fast what's the difference between the providers and how they work in general.



