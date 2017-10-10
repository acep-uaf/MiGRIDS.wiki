# Introduction
The associated dispatch controls for each component in the model are collected in **descriptor** files. These files are all in XML-format with a minimum of nested tags. That is, the generally preferred way of approaching placement of single-value information is in `value`-attributes of appropriately named tags. Where applicable a `unit`-attributed should also carry the units of the associated `value`-attribute. 

Where tuples of triples are concerned, each member of the multiple shall be assigned a dedicated tag, again with `value` and `unit` attribute as needed. 

The following lists and links the available **descriptor** files.

## Interfaces

### `componentDispatchControlDescriptorInterface.xml`
The root interface for all component dispatch controls is described in [`componentDispatchControlDescriptorInterface`](https://github.com/mmuellerstoffels/GBSTools/wiki/componentDispatchControlDescriptorInterface). 

## Implementations
The following lists, in alphabetical order, implementations of the root interface. Generally, a generic implementation for a particular component exists. Note though that for specific model runs, it is desirable to update these generic descriptors as much as possible with specifics. 

### `eesDispatchControlDescriptor.xml`
The [`eesDispatchControlDescriptor`](https://github.com/mmuellerstoffels/GBSTools/wiki/eesDispatchControlDescriptor.xml-:-Electrical-Energy-Storage-System-Dispatch-Control) file implements a generic electrical energy storage system dispatch control. 

### `esDispatchControlDescriptor.xml`
The [`esDispatchControlDescriptor`](https://github.com/mmuellerstoffels/GBSTools/wiki/esDispatchControlDescriptor.xml-:-Energy-Storage-System-Dispatch-Control) file implements a generic energy storage system dispatch control. It has two children that are more specific for electrical and thermal energy storage respectively.

### `genDispatchControlDescriptor.xml`
The [`genDispatchControlDescriptor`](https://github.com/mmuellerstoffels/GBSTools/wiki/genDispatchControlDescriptor.xml-:-Diesel-Generator-Dispatch-Control) file implements a generic diesel generator dispatch control. 

### `generalParametersDispatchControlDescriptor.xml`
The [`generalParametersDispatchControlDescriptor`](https://github.com/mmuellerstoffels/GBSTools/wiki/generalParameterDispatchControlDescriptor.xml-:-General-Parameters-for-Running-Dispatch-Control) file describes general control parameters. 

### `smoothDispatchControlDescriptor.xml`
The [`smoothDispatchControlDescriptor`](https://github.com/mmuellerstoffels/GBSTools/wiki/smoothDispatchControlDescriptor.xml-:-General-Parameters-for-Running-Dispatch-Control) file describes smoothing control parameters. 

### `wtgDispatchControlDescriptor.xml`
The [`wtgDispatchControlDescriptor`](https://github.com/mmuellerstoffels/GBSTools/wiki/wtgDispatchControlDescriptor.xml-:-Wind-Turbine-Dispatch-Control) file implements a generic wind turbine dispatch control. 




