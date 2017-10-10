For inherited tags that have not been modified please see the [`componentDispatchControlDescriptorInterface`](https://github.com/mmuellerstoffels/GBSTools/wiki/componentDispatchControlDescriptorInterface) documentation. 

If a tag is inherited, but has been modified or limited in its use it is denoted with an * in the title.

### `childOf` tag*
The `childOf` tag names the direct parent. For the `smoothDispatchControlDescriptor` implementation this is `componentDispatchControlDescriptorInterface`implementation.

### `lowerCut` tag
The `lowerCut` tag is the cut off frequency used in the FIR filter. A value of zero indicates no smoothing.  This is used in conjunction with the number of taps specified in the control descriptions for each component. 

***Attributes:***

`value`: Default is 0 Hz. 

`unit`: Hz. 