# Introduction
All component features relevant to the model and analysis are collected in **descriptor** files. These files are all in XML-format with a minimum of nested tags. That is, the generally preferred way of approaching placement of single-value information is in `value`-attributes of appropriately named tags. Where applicable a `unit`-attributed should also carry the units of the associated `value`-attribute. 

Where tuples of triples are concerned, each member of the multiple shall be assigned a dedicated tag, again with `value` and `unit` attribute as needed. 

The following lists and links the available **descriptor** files.

## Interfaces

### `componentDescriptorInterface.xml`
The root interface for all components is described in [`componentDescriptorInterface.xml`](https://github.com/mmuellerstoffels/GBSTools/wiki/componentDescriptorInterface.xml). 

## Implementations
The following lists implementations of the root interface. Generally, a generic implementation for a particular component exists. Note though that for specific model runs, it is desirable to update these generic descriptors as much as possible with specifics. 

### `genDescriptor.xml` : Diesel Electric Generator
The [`genDescriptor.xml`](https://github.com/mmuellerstoffels/GBSTools/wiki/genDescriptor.xml-:-Diesel-Electric-Generator) file implements a generic diesel electric generator.

### `wtgDescriptor.xml` : Wind Turbine Generator
The [`wtgDescriptor.xml`](https://github.com/mmuellerstoffels/GBSTools/wiki/wtgDescriptor.xml-:-Wind-Turbine-Generator) file implements a generic wind turbine generator.



