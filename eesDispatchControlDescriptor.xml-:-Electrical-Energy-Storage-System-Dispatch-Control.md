For inherited tags that have not been modified please see the [`componentDispatchControlDescriptorInterface`](https://github.com/mmuellerstoffels/GBSTools/wiki/componentDispatchControlDescriptorInterface) documentation. 

If a tag is inherited, but has been modified or limited in its use it is denoted with an * in the title.

### `childOf` tag*
The `childOf` tag names the direct parent. For the `eesDispatchControlDescriptor` implementation this is the `esDispatchControlDescriptor`implementation.

### `essSrcTime` tag
The `essSrcTime` tag is the minimum amount of time that the ess must be able to discharge for at the current level of SRC that it is supplying. 

***Attributes:***

`value`: Default is 120 s.

`Unit`: Seconds. 

### `essdispatchTime` tag
The `essdispatchTime` tag is the minimum amount of time that the ESS must be able to supply the load for in order to be considered as an active discharge option in the diesel schedule.

***Attributes:***

`value`: Default is 0.5 hr. 

`unit`: Hours.

### `prevESSTime` tag
The `prevESSTime` tag defines how far back is used to assess what percentage of the current ESS charge came from the diesel generator. This is used in the dispatch schedule to determine the cost of discharging the ESS to supply the load for peak shaving or load leveling purposes. Units are hours. 

***Attributes:***

`value`: Default is 24 hr.

`unit`: Hours. 

### `essCost` tag
The `essCost` tag is the cost of discharging the ESS that is above the fuel cost that went into charging it. It is stated as a fuel consumption per kWh, L/kWh. It is added to the effective fuel consumption of discharging the ESS resulting from chargning it with the diesel generators. The cost is used to account for non-fuel costs of discharging the ESS including maintenance and lifetime costs. This should be updated to avoid overuse of the ESS.

***Attributes:***

`value`: Default is 0.

`unit`: L/kWh.



