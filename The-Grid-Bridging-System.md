The Grid Bridging System (GBS) is envisioned to be a small energy storage system intended to provide sufficient power and energy to allow for starting a larger diesel in the event of a drop in renewable power output. The main advantage of the GBS is that it will allow to operate with smaller DEG online and higher load factors, which should result in direct cost savings. 

The file `eesDescriptor.xml` implements a generic energy storage description. 

Tags denoted by \* in their header are inherited without change from the [`componentDescriptorInterface.xml`](https://github.com/mmuellerstoffels/GBSTools/wiki/Component-Specification) or intermediate parents if applicable. Tags denoted with \# in their header are inherited with modification from the parent interface. All other tags are additions specific to this implementation. 

## Root tag - `component`\*
The root tag has to be present in any component description. 

**Attributes:**

`name`: the name under which the particular component is known.

### `type` tag \#
Energy storage systems are 'sink-source'. They are able to charge and discharge.  

**Attributes:**

`value`: this is a component that can be charged up from the grid or discharge back onto the grid. 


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

### `lossMap` 
lossMap' describes the loss experienced by the energy storage system for each state of power and energy. they are described by the tuples 'p' for power, 'e' for the state of charge and 'loss' for the loss. Units for power are P.U. of nameplate power capacity. Positive values of power are used for discharging and negative values for charging. Units for 'e' are P.U. nameplate energy capacity. It should be between 0 and 1. This should include all losses including secondary systems. Units for loss are kW. Default values are data points at -1, 0 and 1 pu power, 0 and 1 pu SoC and 0 loss.

**Attributes:**

`p`: a tuple of power values in P.U. of nameplate capacity.
 
`e`: is a tuple of the state of charge in P.U. of nameplate energy capacity. 

'loss' is a tuple of loss rates in kW. 

### `faultCurrent`
Describes the fault current available from the ESS.

**Attributes:**

`c`: a tuple describing the number of cycles the fault current can be sustained for. Default value is one data point at 5.

`fac`: is the available fault current corresponding to the number of cycles in 'c'. Units are in P.U. of nameplate capacity.  Default value is one data point at 1, i.e. no fault current capability.  

### `overLoad`
Describes the overload capability of the ESS. 

**Attributes:**

`t`: a tuple describing the time that it is overloaded for in hours. Default is one value of 1 hr. 

`ol`: is the overload capability corresponding to the duration in 't'. It is defined in P.U. of nameplate capacity. Default is one value of 1 pu, i.e. no overload capability. 

###`loadFactor24Hr`
Is the maximum average loading that the ESS is rated for in a 24 hour period.  

**Attributes:**

`value`: the maximum average loading over a 24 hour period. The default is 1 pu. 

`unit`: units of the `value` attribute. This is a string. Default is 'P.U.'. 

### `heatingFuelConsumption`
Describes the fuel that is consumed to keep the ess warm. It is described by two tuples: 'temp' is the ambient temperature in Celsius. 'hfc' is the heating fuel consumption in L/hr. Default is one data point at 0 degree Celsius of 0 L/hr. 

**Attributes:**

`temp`: the ambient temperature. This is a tuple of numbers. Units are in degrees Celsius. 

`hfc`: the heating fuel consumption corresponding to the ambient temperature. This is a tuple of numbers. Units are L/hr. 
 
### `chargeRate`
Describes the fraction of power that it would take to fully charge or discharge the ESS that the ESS is limited to charging or discharging at. This creates charging and discharging curves that exponentially approach full and zero charge. 'value' should be between 0 and 1. Default value is 0.1.  -->
