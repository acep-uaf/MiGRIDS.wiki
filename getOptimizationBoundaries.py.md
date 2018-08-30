This method represents an interface for optimization boundary calculation. Connected methods are meant to narrow down the ranges of power and energy capacity of an energy storage system that should be considered during optimization in order to reduce compute time and help optimization algorithms to find physically realistic solutions. 

The configuration of the actually connected calculation method should be declared in the pertinent [`optimizerConfig.xml`](../wiki/optimizerConfig.xml) file, in the tag `optimizationEnvelopeMethod`.

The below flow diagram depicts how the interface works. 

![getOptimizationBoundaries flow diagram](https://github.com/mmuellerstoffels/GBSTools/blob/master/GBSTool/Resources/documentationImages/GBSOptimizer%20Flow%20Diagram%20-%20getOptimizationBoundaries.png)