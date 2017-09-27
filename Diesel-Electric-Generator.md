The file `degDescriptor.xml` implements a generic diesel generator description. 

Tags denoted by \* in their header are inherited without change from the [`componentDescriptorInterface.xml`](https://github.com/mmuellerstoffels/GBSTools/wiki/Component-Specification) or intermediate parents if applicable. Tags denoted with \# in their header are inherited with modification from the parent interface. All other tags are additions specific to this implementation. 

## Root tag - `component`\*
The root tag has to be present in any component description. 

**Attributes:**

`name`: the name under which the particular component is known.

### `type` tag \#
Diesel generators are generally classified as a source. 

**Attributes:**

`value`: this is a component that provides electric energy to the grid. A source may be connected to a form of energy storage that cannot be replenished by the grid, e.g., a fuel tank, or may use a 'fleeting' resource to provide power, e.g., wind or solar power. 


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

### `fuelCurve` 
Describes the fuel consumption of the diesel generator as per its power output. 

**Attributes:**

`p`: a tuple of power values in P.U. of nameplate capacity.
 
`fc`: is a tuple of fuel consumption values corresponding to the power output in L/hr.

### `heatRecovery`
Describes the amount of usable heat that comes off the engine per power output for thermal loads. 

**Attributes:**

`p`: is a tuple of power values in P.U. of nameplate capacity.

`ho`: is a tuple of heat output values corresponding to the power output value in 'p', Units: btu/hr. 

### `MOL`
Defines the minimum optimal loading of the generator. 

**Attributes:**

`value`: the minimal optimal loading. Use a decimal number between 0 and 1. Default value is 0.4. 

`unit`: units of the `value` attribute. This is a string. Default is P.U. 

### `faultCurrent`
Describes the fault current available from the diesel generator.

**Attributes:**

`c`: a tuple describing the number of cycles the fault current can be sustained for. Default value is one data point at 5.

`fac`: is the available fault current corresponding to the number of cycles in 'c'. Units are in P.U. of nameplate capacity.  Default value is one data point at 1, i.e. no fault current capability.  

### `overLoad`
Describes the overload capability of the diesel generator. 

**Attributes:**

`t`: a tuple describing the time that it is overloaded for in hours. Default is one value of 1 hr. 

`ol`: is the overload capability corresponding to the duration in 't'. It is defined in P.U. of nameplate capacity. Default is one value of 1 pu, i.e. no overload capability. 

###`loadFactor24Hr`
Is the maximum average loading that the diesel generator is rated for in a 24 hour period. This will differ depending on if it is rated as a Prime, Standby or Continuous generator and by manufacturer. 

**Attributes:**

`value`: the maximum average loading over a 24 hour period. The default is 1 pu. 

`unit`: units of the `value` attribute. This is a string. Default is 'P.U.'. 

### `minRunTime`
Describes the minimum amount of time that a diesel generator should run online for before being turned off. This will be followed except in situations which require the unit to be brought offline earlier to avoid a critical situation. 

**Attributes:**

`value`: the minimum amount of time the diesel generator should run online for before being turned off. Default value is 1 hour.

`unit`: units of the 'value' attribute. This is a string. Default is 'hr'. 

### `startTime`
Describes the amount of time it takes a hot diesel generator to be brought online. This means cranking,
synchronizing, connecting and ramping to full load capability. Units: seconds. Default is 30.

**Attributes:**

`value`: the time it takes to bring a hot engine online. Default is 30 min. 

`unit`: units of the 'value' attribute. This is a string. Default is 's'

### `heatingFuelConsumption`
Describes the fuel that is consumed to keep the engine hot. This is only used when it is offline and hot. It is described by two tuples: 'temp' is the ambient temperature in Celsius. 'hfc' is the heating fuel consumption in L/hr. Default is one data point at 0 degree Celsius of 0 L/hr. 

**Attributes:**

`temp`: the ambient temperature. This is a tuple of numbers. Units are in degrees Celsius. 

`hfc`: the heating fuel consumption corresponding to the ambient temperature. This is a tuple of numbers. Units are L/hr. 
 




