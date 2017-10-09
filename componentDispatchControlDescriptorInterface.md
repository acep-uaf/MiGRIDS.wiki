The general component description interface is found in `componentDispatchControlDescriptorInterface.xml`. The following tags are described in this file and should exist in any child. 

## Root tag - `componentDispatchControl`
The root tag has to be present in any component description. 

**Attributes**:
`name`: the name under which the particular component dispatch control is known.

### `ntaps` tag
The `ntaps` tag describes the number of FIR filter taps to smooth the loading on the component using energy storage. This is used in conjunction with FIR filter parameters specified in `SmoothLoadingDispatchDescriptor`. A value of 0 indicates no filtering.

***Attributes:***

`value`: The number of taps. Default is 0.

`unit`: NONE. 

