# Introduction
The associated dispatch controls for each component in the model are collected in **descriptor** files. These files are all in XML-format with a minimum of nested tags. That is, the generally preferred way of approaching placement of single-value information is in `value`-attributes of appropriately named tags. Where applicable a `unit`-attributed should also carry the units of the associated `value`-attribute. 

Where tuples of triples are concerned, each member of the multiple shall be assigned a dedicated tag, again with `value` and `unit` attribute as needed. 

The following lists and links the available **descriptor** files.

## Interfaces

### `componentDispatchControlDescriptorInterface.xml`
The root interface for all component dispatch controls is described in [`componentDispatchControlDescriptorInterface`](https://github.com/mmuellerstoffels/GBSTools/wiki/componentDispatchControlDescriptorInterface). 

## Implementations
The following lists, in alphabetical order, implementations of the root interface. Generally, a generic implementation for a particular component exists. Note though that for specific model runs, it is desirable to update these generic descriptors as much as possible with specifics. 








