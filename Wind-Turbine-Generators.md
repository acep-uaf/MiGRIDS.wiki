The file `wtgDescriptor.xml` implements a generic wind turbine generator description. 

Tags denoted by \* in their header are inherited without change from the [`componentDescriptorInterface.xml`](https://github.com/mmuellerstoffels/GBSTools/wiki/Component-Specification) or intermediate parents if applicable. Tags denoted with \# in their header are inherited with modification from the parent interface. All other tags are additions specific to this implementation. 

## Root tag - `component`\*
The root tag has to be present in any component description. 

**Attributes:**

`name`: the name under which the particular component is known.

### `type` tag \#
Wind turbine generators are generally classified as a source. 

**Attributes:**

`value`: this is a component that provides electric energy to the grid. A source may be connected to a form of energy storage that cannot be replenished by the grid, e.g., a fuel tank, or may use a 'fleeting' resource to provide power, e.g., wind or solar power. 


### `PInMaxPa` tag \*
Describes the maximum real power the component can receive from the grid. This should be zero if the unit is a source.

**Attributes:**

`value`: the actual nameplate value. Use an integer number. Default value is 0. 

`unit`: units of the `value` attribute. This is a string. Default is kW. 

### `QInMaxPa` tag \*
Describes the maximum reactive power the component can receive from the grid. This should be zero if the unit is a source.

**Attributes:**

`value`: the actual nameplate value. Use an integer number. Default value is 0. 

`unit`: units of the `value` attribute. This is a string. Default is kvar. 

### `POutMaxPa` tag \*
Describes the maximum real power the component can deliver to the grid. This should be zero if the unit is a sink.

**Attributes:**

`value`: the actual nameplate value. Use an integer number. Default value is 0. 

`unit`: units of the `value` attribute. This is a string. Default is kW. 

### `QOutMaxPa` tag \*
Describes the maximum reactive power the component can deliver to the grid. This should be zero if the unit is a sink.

**Attributes:**

`value`: the actual nameplate value. Use an integer number. Default value is 0. 

`unit`: units of the `value` attribute. This is a string. Default is kvar. 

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

### `powerCurveDataPoints` tag 
This, together with `cutInWindSpeed`, `cutOutWindSpeedMax`, and `cutOutWindSpeedMin`, describes the power output of the wind turbine as a function of wind speed. The data is organized in tuples of a wind speed and power value. A minimum of two tuples is required, more is better. Building of a continuous power curve will be handled by `wtgPowerCurveAssembler.py`.

#### `ws` and `p` tags
These tags a nodes in the `powerCurveDataPoints` tag. They always have to appear in tuples. There always has to be a minimum of two tuples. Each tag contains a `value` attribute. The `ws` value attributed contains a wind speed value with units m/s (in `unit` attribute). The default value is zero. The `p` value attribute contains a wind turbine power output with units kW (in `unit` attribute). The default value is zero. 

### `cutInWindSpeed` tag
This describes the minimum wind speed required for a wind turbine to **begin** producing power. Note that this value can and should be higher that the minimum wind speed a wtg will produce power at, which is described in `cutOutWindSpeedMin`.

***Attributes:***

`value`: the cut in wind speed. Default value 0.

`unit`: units are m/s.

### `cutOutWindSpeedMin` tag
This describes the minimum wind speed at which a turbine produces power. 

***Attributes:***

`value`: the minimum cutout wind speed. Default value 0.

`unit`: units are m/s.

### `cutOutWindSpeedMax` tag
This describes the maximum wind speed at which a turbine produces power. Beyond this the turbine shuts off for self-protection.

***Attributes:***

`value`: the maximum cutout wind speed. Units: m/s. Default value 0. 

`unit`: units are m/s.