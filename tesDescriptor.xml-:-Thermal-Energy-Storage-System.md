The file `tesDescriptor.xml` implements a generic energy storage description. 

Tags denoted by \* in their header are inherited without change from the [`componentDescriptorInterface.xml`](https://github.com/mmuellerstoffels/GBSTools/wiki/Component-Specification) or intermediate parents if applicable. Tags denoted with \# in their header are inherited with modification from the parent interface. All other tags are additions specific to this implementation. 

## Root tag - `component`\*
The root tag has to be present in any component description. 

**Attributes:**

`name`: the name under which the particular component is known.

### `type` tag \#
thermal storage systems are 'sink'. They are can only absorb power.  

**Attributes:**

`value`: this should be set to 'sink'. 


### `PInMaxPa` tag \*
Describes the maximum real power the component can receive from the grid. This should be zero if the unit is a source.

**Attributes:**

`value`: the actual nameplate value. Use an integer number. Default value is 0. 

`units`: units of the `value` attribute. This is a string. Default is kW. 

### `QInMaxPa` tag \*
Describes the maximum reactive power the component can receive from the grid. This should be zero if the unit is a source.

**Attributes:**

`value`: the actual nameplate value. Use an integer number. Default value is 0. 

`units`: units of the `value` attribute. This is a string. Default is kvar. 

### `POutMaxPa` tag \*
Describes the maximum real power the component can deliver to the grid. This should be zero if the unit is a sink.

**Attributes:**

`value`: the actual nameplate value. Use an integer number. Default value is 0. 

`units`: units of the `value` attribute. This is a string. Default is kW. 

### `QOutMaxPa` tag \*
Describes the maximum reactive power the component can deliver to the grid. This should be zero if the unit is a sink.

**Attributes:**

`value`: the actual nameplate value. Use an integer number. Default value is 0. 

`units`: units of the `value` attribute. This is a string. Default is kvar. 

### `isVoltageSource` tag \*
Defines if this unit can provide var-control. That is, can act as a voltage reference for other units.

**Attributes:**

`value`: TRUE if voltage source. FALSE otherwise (default). 

### `isFrequencyReference` tag \*
Defines if this unit can provide a frequency reference for the grid. Together with the `isVoltageSource` and `isLoadFollowing` tag (all three have to be true) this comprises a 'grid forming' service to the grid. 

**Attributes:**

`value`: TRUE if the unit can provide reference frequency. FALSE otherwise (default). 

### `isLoadFollowing` tag \*
Defines if the unit can follow demand within its envelope of nameplate real/reactive power capabilities. Note that sinks may also be able to load follow, e.g. a frequency aware secondary load controller. Thus, not all load following units may be grid forming. Load following generally is expected to be an autonomous function of local controls based on frequency or voltage measurements. 

**Attributes:**

`value`: TRUE if load following capable. FALSE otherwise (default). 

### `isCurtailable` tag \*
Defines if the output/input of the component can be clamped to a maximum value that is less than the respective nameplate maximum regardless of resource availability. 

**Attributes:**

`value`: TRUE is curtailment capable. FALSE otherwise (default).

### `isThreePhase` tag \*
Describes if the unit is three phase (either 3 or 4 wire). 

**Attributes:**

`value`: TRUE if three phase (default). FALSE otherwise. 

### `isDelta` tag \*
Describes if the unit is delta connected. 

**Attributes:**

`value`: TRUE if delta connected (default). FALSE if wye connected. 

### `connectionType` tag \*
Describes which phases are connected, if a neutral is present, etc. 

**Attribute:**

`value`: default is 0, which has no meaning and always requires to be changed to one of the following. 1: phase A and neutral; 2: phase B and neutral; 3: phase C and neutral; 4: phase A and B and neutral; 5: phase A and C and neutral; 6: phase B and C and neutral; 7: phase A, B, C, and neutral without ground bonding; 8: phase A, B, C, and bonded neutral. 

### `isDiscrete` 
Describes if the available load levels of the thermal storage are discrete load levels. If this is set to 'TRUE' parameter `discreteLoadLevels` must be set indicating the available load levels. If there is only one available load level, set the value to 'TRUE' and set `discreteLoadLevels` to the one level.
 
**Attributes:**

`value`: TRUE if only discrete power levels can be used. False otherwise. Default if FALSE.
 
`unit`: there are no units. 

### `DiscreteLoadLevels`
Describes the available load levels if `isDiscrete` is set to TRUE. It is described by the tuples `p` and `q` for real and reactive power. 
  
**Attributes:**

#### `p`

`value`: discrete real power levels. Default is 0. 

`unit`: kW

#### `q`

`value`: discrete reactive power levels. Default is 0. 

`unit`: kvar

### `thermalCapacity`
Is the thermal capacity of the thermal storage. 

**Attributes:**

`value`: Default is 0. 

`unit`: J/K. 

### `thermalConductance`
Describes the thermal conductance of the thermal storage. Thermal convection and radiation will be assumed to be 10% of the calculated conductance loss and will be accounted for by adding 10% to the calculated thermal losses (http://www.process-heating.com/articles/87988-calculating-heat-loss).
 
**Attributes:**

`value`: Default is 0. 

`unit`: W/K. 

### `conversionEfficiency`
Describes the efficiency of converting electrical to thermal energy. There are no units. It is expressed as a decimal between 0 and 1.
 
**Attributes:**

`value`: Default is 1, i.e. 100% efficient. 

`unit`: NONE. 

### `amdbientTemperature`
Describes the ambient temperature around the thermal storage. If 'useAmbientTemperatureProfile' is a set to FALSE, then the temperature listed here will be used as the ambient temperature to calculate heat loss. If it is set to TRUE, this value is not used. 
 
**Attributes:**

`value`: Default is 289. 

`unit`: K. 

### `useAmbientTemperatureProfile`
The `useAmbientTemperatureProfile` tag is a bool value that indicates whether or not to use a temperature profile for ambient temperatures. If set to TRUE, a temperature profile saved at ..... will be used. Default is FALSE.
 
**Attributes:**

`value`: Default is FALSE. 

`unit`: NONE. 
