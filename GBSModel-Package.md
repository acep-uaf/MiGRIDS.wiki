The GBSModel Package contains code that is core to running a single simulation of a time-series energy balance model (TSEBM). It also contains several sub-packages with resources for correct model setup. 

[ADD MORE DESCRIPTION HERE REGARDING SETUP, ETC.]

During a time-step in the TSEMB the system calculates the energy balance, then checks if the current system state infringes on given boundary conditions that should trigger a transition in system state. If a such a condition is triggered either a timer is started (straight time or cumulative energy over a maximum time) or a system state transition is triggered (either because a timer is expired, or because immediate action is required when a particular condition is met). System state transitions require dispatch decisions to be made. The figure shows the conceptual flow of a model time-step. 

![Conceptual Flow of a TSEBM time-step](https://user-images.githubusercontent.com/11688057/33266158-aa96e566-d374-11e7-8747-8fd723c3db8a.png)

A detailed list of operating conditions and triggers is compiled in [this Wiki-page](https://github.com/mmuellerstoffels/GBSTools/wiki/GBSModel-Package-Triggers/)

* [Control Package](https://github.com/acep-uaf/GBSTools/wiki/GBSModel-Controls-Package)
* [Components Package)(https://github.com/acep-uaf/GBSTools/wiki/GBSModel-Components-Package)
* [Operational Package](https://github.com/acep-uaf/GBSTools/wiki/GBSModel-Operational-Package)

The core of the GBSModel Package is a hierarchy of classes which define the power system and control its operation:
* [SystemOperations Class](https://github.com/mmuellerstoffels/GBSTools/wiki/SystemOperations-Class)
* [Powerhouse Class](https://github.com/mmuellerstoffels/GBSTools/wiki/Powerhouse-Class)
* [Generator Class](https://github.com/mmuellerstoffels/GBSTools/wiki/Generator-Class)
* [Windfarm Class](https://github.com/mmuellerstoffels/GBSTools/wiki/Windfarm-Class)
* [WindTurbine Class](https://github.com/mmuellerstoffels/GBSTools/wiki/WindTurbine-Class)
* [Solarfarm Class](https://github.com/mmuellerstoffels/GBSTools/wiki/Solarfarm-Class)
* [PvSystem Class](https://github.com/mmuellerstoffels/GBSTools/wiki/PvSystem-Class)
* [ElectricalEnergyStorageSystem Class](https://github.com/acep-uaf/GBSTools/wiki/ElectricalEnergyStorageSystem-Class)
* [ElectricalEnergyStorage Class](https://github.com/acep-uaf/GBSTools/wiki/ElectricalEnergyStorage-Class)
* [ThermalEnergyStorageSystem Class](https://github.com/acep-uaf/GBSTools/wiki/ThermalEnergyStorageSystem-Class)
* [ThermalEnergyStorage Class](https://github.com/acep-uaf/GBSTools/wiki/ThermalEnergyStorage-Class)
* [Demand Class](https://github.com/mmuellerstoffels/GBSTools/wiki/Demand-Class)