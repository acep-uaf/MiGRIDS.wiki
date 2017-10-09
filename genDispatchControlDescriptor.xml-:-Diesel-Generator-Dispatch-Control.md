For inherited tags that have not been modified please see the [`componentDispatchControlDescriptorInterface`](https://github.com/mmuellerstoffels/GBSTools/wiki/componentDispatchControlDescriptorInterface) documentation. 

If a tag is inherited, but has been modified or limited in its use it is denoted with an * in the title.

### `childOf` tag*
The `childOf` tag names the direct parent. For the `genDispatchControlDescriptor` implementation this is `componentDispatchControlDescriptorInterface`implementation.

### `maxDiesCapCharge` tag
The `maxDiesCapCharge` tag is the maximum capacity that charging the ESS can increase the diesel loading to. It depends on the state of charge of the ESS. It is defined by the tuple 'mdcc' which is the maximum diesel loading and the tuple 'soc' which is the corresponding state of charge of the ESS. Units for 'mdcc' are P.U. of nameplate capacity of the diesel generator. Units for 'soc' are P.U. of ESS nameplate energy capacity. Default values for 'mdcc' are 0.65, 0.75, 0.85 and 0.9. The corresponding default values for 'soc' are 1, 0.3, 0.1 and 0.

***Attributes:***

#### `mdcc`

`value`: Default values are 0.65, 0.75, 0.85 and 0.9.

`unit`: Per unit of diesel nameplate capacity, pu. 

### `e`
