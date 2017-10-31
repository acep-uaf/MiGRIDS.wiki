The `wtgCurveAssembler` module contains a class that assembles the necessary methods to estimate a wind turbine power curve at 0.1 m/s wind speed intervals from power data given at a lesser number of wind speed data points. 

Several methods are useful in estimating power curves for wind turbines. For now, this module only implements
calculation of via cubic splines. For a source discussing splines and other methods of estimation see [Sohoni, Gupta and Nema, 2016](https://www.hindawi.com/journals/jen/2016/8519785/)

**Assumptions**:
    
**Inputs**: data used as input is already from a cleaned up power curve. This tool is not intended to produce a power curve from operational time-series data, which would require cleaning and filtering. Thus, __it is required that for each wind speed value one and only one power value exists__. That is, temperature compensations, if desired will have to be handled separately.
* __cutOutWindSpeedMax__ describes the point beyond which the turbine is shut off for protection. Right at this point, it produces power at nameplate capacity levels (unless a specific and different value is given). Beyond this point the turbine is stopped and P = 0 kW.

* __cutOutWindSpeedMin__ describes the point where the turbine does not produce power any longer, e.g. P = 0 kW at this wind speed.

* __cutInWindSpeed__ is the minimum wind speed at which a stopped turbine starts up. At this point power production is immediately greater zero, i.e. cutOutWindSpeedMin < cutInWindSpeed.

