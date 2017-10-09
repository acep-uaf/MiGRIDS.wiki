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




