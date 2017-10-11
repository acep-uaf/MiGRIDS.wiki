For inherited tags that have not been modified please see the [`componentDescriptorInterface.xml`](https://github.com/mmuellerstoffels/GBSTools/wiki/componentDescriptorInterface.xml) documentation. 

If a tag is inherited, but has been modified or limited in its use it is denoted with an * in the title.

### `childOf` tag*
The `childOf` tag names the direct parent. For the `genDescriptor` implementation this is `componentDescriptorInterface`. 

### `type` tag*
Diesel generators are generally classified as a source. 

**Attributes:**

`value`: this is a component that provides electric energy to the grid. A source may be connected to a form of energy storage that cannot be replenished by the grid, e.g., a fuel tank, or may use a 'fleeting' resource to provide power, e.g., wind or solar power. 

### `fuelCurve` 
Describes the fuel consumption of the diesel generator as per its power output. 

**Attributes:**

`pPu`: a power value in P.U. of nameplate capacity.
 
`massFlow`: is the fuel consumption value corresponding to the power output in kg/s.

### `maxDiesCapCharge` tag
The `maxDiesCapCharge` tag is the maximum capacity that charging the ESS can increase the diesel loading to. It depends on the state of charge of the ESS. It is defined by the tuple 'mdcc' which is the maximum diesel loading and the tuple 'soc' which is the corresponding state of charge of the ESS. Units for 'mdcc' are P.U. of nameplate capacity of the diesel generator. Units for 'soc' are P.U. of ESS nameplate energy capacity. Default values for 'mdcc' are 0.65, 0.75, 0.85 and 0.9. The corresponding default values for 'soc' are 1, 0.3, 0.1 and 0.

***Attributes:***

#### `mdcc`

`value`: Default values are 0.65, 0.75, 0.85 and 0.9.

`unit`: Per unit of diesel nameplate capacity.
### `e`

`value`: Default values that correspond to the values for `mdcc` are 1, 0.3, 0.1 and 0.

`unit`: Per unit of energy storage energy capacity.

### `mol` tag
The `mol` tag describes the minimum optimal loading. 

***Attributes:***

`value`: Default value is 0.4 pu. 

`unit`: Per unit diesel generator capacity. 

### `minRunTime` tag
The `minRunTime` tag is the minimum amount of time that the diesel generator should run online for before being brought offline. This will be followed except in situations which require the unit to be brought offline earlier to avoid critical situations.

***Attributes:***

`value`: Default is 1 hr. 

`unit`: Hours. 

### `startTime` tag
The `startTime` tag is the amount of time it takes a hot diesel generator to be brought online. This means cranking,  synchronizing, connecting and ramping to full load capability.  

***Attributes:***

`value`: Default is 30.

`unit`: Seconds. 

### `startCost` tag
The `startCost` tag is the equivalent of the cost associated with starting the diesel generator in liters of diesel. This is used in the dispatch schedule to decide whether to switch or not. Default is 0. This should be updated to  minimize diesel switching. This will be divided by the 'minRunTime' to get an L/hr value that will be added to the  predicted fuel consumption of the diesel generators.

***Attributes:***

`value`: Default is 0.

`unit`: Liters. 

### `ntaps` tag
The `ntaps` tag describes the number of FIR filter taps to smooth the loading on the diesel generator using energy storage. This is used in conjunction with FIR filter parameters specified in `generalControlParametersInterface.xml`. A value of 0 indicates no filtering.

***Attributes:***

`value`: The number of taps. Default is 0.

`unit`: NONE. 


