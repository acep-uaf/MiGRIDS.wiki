# Introduction
This section will provide specifications for each component as it is represented in the model. The specification for each component will include the minimum data streams and meta-data requirements to make the model work. 

The following components have been identified:
* [Diesel Electric Generators] (https://github.com/mmuellerstoffels/GBSTools/wiki/Diesel-Electric-Generators)
* [Wind Turbine Generators](https://github.com/mmuellerstoffels/GBSTools/wiki/Wind-Turbine-Generators)
* Diversion Loads
* Secondary Load Controllers
* Distribution Grid
* Electrical Energy Storage Systems
* Thermal Energy Storage Systems

Generally, system components should follow an overarching component interface which then is refined for each component's specific and special features. 

Components should be defined in an XML schema such that they can easily be read into various points of the software tool. 

# General component description
The general component description interface is found in `componentDescriptorInterface.xml`. The following tags are described in this file and should exist in any child. 

## Root tag - `component`
The root tag has to be present in any component description. 

**Attributes**:
`name`: the name under which the particular component is known.

### `type` tag
The type tag describes the general component type, and hence it's general capabilities. The options are `sink`, `source`, `sink-source` and `grid`.

**`sink`**: this is a component that consumes electric energy provided to it by the grid. A sink may just consume energy directly, or it may have a storage system attached to it that does not allow for re-extraction of electrical energy. 

**`source`**: this is a component that provides electric energy to the grid. A source may be connected to a form of energy storage that cannot be replenished by the grid, e.g., a fuel tank, or may use a 'fleeting' resource to provide power, e.g., wind or solar power. 

**`sink-source`**: this is a component that can provide or consume electric energy and thus has some form of energy storage capacity attached that allows input **and* extraction of electrical energy. 

**`grid`**: this is a component that conducts electric energy.

### `PInMaxPa` tag
Describes the maximum real power the component can receive from the grid. This should be zero if the unit is a source.

**Attributes:**

`value`: the actual nameplate value. Use an integer number. Default value is 0. 

`units`: units of the `value` attribute. This is a string. Default is kW. 

### `QInMaxPa` tag
Describes the maximum reactive power the component can receive from the grid. This should be zero if the unit is a source.

**Attributes:**

`value`: the actual nameplate value. Use an integer number. Default value is 0. 

`units`: units of the `value` attribute. This is a string. Default is kvar. 

### `POutMaxPa` tag
Describes the maximum real power the component can deliver to the grid. This should be zero if the unit is a sink.

**Attributes:**

`value`: the actual nameplate value. Use an integer number. Default value is 0. 

`units`: units of the `value` attribute. This is a string. Default is kW. 

### `QOutMaxPa` tag
Describes the maximum reactive power the component can deliver to the grid. This should be zero if the unit is a sink.

**Attributes:**

`value`: the actual nameplate value. Use an integer number. Default value is 0. 

`units`: units of the `value` attribute. This is a string. Default is kvar. 


# Diesel Electric Generators
