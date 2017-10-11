# Introduction
The associated dispatch controls for each component in the model are collected in **descriptor** files. These files are all in XML-format with a minimum of nested tags. That is, the generally preferred way of approaching placement of single-value information is in `value`-attributes of appropriately named tags. Where applicable a `unit`-attribute should also carry the units of the associated `value`-attribute. 

Where tuples or triples are concerned, each member of the multiple shall be assigned a dedicated tag, again with `value` and `unit` attribute as needed. 

The following lists and links the available **descriptor** files.

## Interfaces

### `generalControlParametersInterface.xml`
The root interface for all component dispatch controls is described in [`generalControlParametersInterface`](https://github.com/mmuellerstoffels/GBSTools/wiki/generalControlParametersInterface). 

