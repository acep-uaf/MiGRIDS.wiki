# NOTICE
***This site is deprecated. See the description in [GBSModel->Resources->Components](https://github.com/mmuellerstoffels/GBSTools/wiki/GBSModel-Resource-Components-Package) for a maintained version.***




# Introduction
This section will provide specifications for each component as it is represented in the model. The specification for each component will include the minimum data streams and meta-data requirements to make the model work. 

The following components have been identified:
* [Diesel Electric Generators](https://github.com/mmuellerstoffels/GBSTools/wiki/Diesel-Electric-Generator)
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

### `isVoltageSource` tag
Defines if this unit can provide var-control. That is, can act as a voltage reference for other units.

**Attributes:**

`value`: TRUE if voltage source. FALSE otherwise (default). 

### `isFrequencyReference` tag
Defines if this unit can provide a frequency reference for the grid. Together with the `isVoltageSource` and `isLoadFollowing` tag (all three have to be true) this comprises a 'grid forming' service to the grid. 

**Attributes:**

`value`: TRUE if the unit can provide reference frequency. FALSE otherwise (default). 

### `isLoadFollowing` tag
Defines if the unit can follow demand within its envelope of nameplate real/reactive power capabilities. Note that sinks may also be able to load follow, e.g. a frequency aware secondary load controller. Thus, not all load following units may be grid forming. Load following generally is expected to be an autonomous function of local controls based on frequency or voltage measurements. 

**Attributes:**

`value`: TRUE if load following capable. FALSE otherwise (default). 

### `isCurtailable` tag
Defines if the output/input of the component can be clamped to a maximum value that is less than the respective nameplate maximum regardless of resource availability. 

**Attributes:**

`value`: TRUE is curtailment capable. FALSE otherwise (default).

### `isThreePhase` tag
Describes if the unit is three phase (either 3 or 4 wire). 

**Attributes:**

`value`: TRUE if three phase (default). FALSE otherwise. 

### `isDelta` tag
Describes if the unit is delta connected. 

**Attributes:**
`value`: TRUE if delta connected (default). FALSE if wye connected. 

### `connectionType` tag
Describes which phases are connected, if a neutral is present, etc. 

**Attribute:**
`value`: default is 0, which has no meaning and always requires to be changed to one of the following. 1: phase A and neutral; 2: phase B and neutral; 3: phase C and neutral; 4: phase A and B and neutral; 5: phase A and C and neutral; 6: phase B and C and neutral; 7: phase A, B, C, and neutral without ground bonding; 8: phase A, B, C, and bonded neutral. 
