# Introduction
The `eesDispatch` modules are used to dispatch the electrical energy storage units (EES) in an electrical energy storage system (EESS). If an `eesDispatch` module is created, then it needs to follow the description below. 

# Input Variables
Input variables depend on which `eesDispatch` module is being used. The input variables will be put into the [projectEesDispatchInputs](https://github.com/acep-uaf/GBSTools/wiki/GBSModel-Resources-Setup-projectEesDispatchInputs) XML file corresponding to that particular `eesDispatch`. For example, the input variables for [eesDispatch0](https://github.com/acep-uaf/GBSTools/blob/master/GBSTool/GBSModel/Controls/eesDispatch0.py) will be stored in [projectEesDispatch0Inputs](https://github.com/acep-uaf/GBSTools/blob/master/GBSTool/GBSModel/Resources/Setup/projectEesDispatch0Inputs.xml). Note that there are no inputs for `eesDispatch0`. 

# Functions
## runDispatch
### Input variables
**eess**: a reference to the instance of the [EESS](https://github.com/acep-uaf/GBSTools/wiki/ElectricalEnergyStorageSystem-Class) object whose EES need to be dispatched. 

**newP**: The desired new real power setpoint. 

**newQ**: This is not implemented yet. It is the desired new reactive power setpoint. 

**newSRC**: The desired spinning reserve capacity (SRC) to be provided by the EESS. 

**tIndex**: The index of the current simulation step. 


# Modules