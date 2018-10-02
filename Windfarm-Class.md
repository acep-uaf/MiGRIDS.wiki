The Windfarm class contains WindTurbine objects that it dispatches based on power set points. 

# Inputs
**wtgIDS**: A list of wind turbine IDs, which should be integers.

**wtgSpeedFiles**: A list of the netCDF files containing the wind speeds at each time step in the simulation. The length of these files must correspond with the length of the load time series file that is in input to the [Demand](https://github.com/acep-uaf/GBSTools/wiki/Demand-Class) class. 

**wtgStates**: A list of the initial wind turbine operating states 0 - off, 1 - starting, 2 - online.

**timeStep**: The timestep the simulation is run at, in seconds. 

**wtgDescriptors**: A list of [wind turbine descriptor XML files](https://github.com/acep-uaf/GBSTools/wiki/wtgDescriptor.xml-:-Wind-Turbine-Generator) for the respective wind turbines listed in `wtgIDS`, this should be a string with a path and file name  relative to the project folder, e.g., `/InputData/Components/wtg1Descriptor.xml`. 

**timeSeriesLength**: the number of steps in the simulation. 

**wtgDispatchFile**: The path to the class that dispatches the wind turbines in the wind farm. Options included in the software package are listed [here](https://github.com/acep-uaf/GBSTools/wiki/wtgDispatch).  A user can also write their own class which needs to follow the rules listed in the previous link.

**wtgDispatchInputsFile**: The path to the [xml file](https://github.com/acep-uaf/GBSTools/wiki/wtgDispatchInputs) that provides the inputs to the wtgDispatch. A copy of this file is saved in the `projectName/Setup/UserInput/` folder. The file name will change to `projectNameWtgDispatch0.py`, for example, where `projectName` is the name of the project.  If the user writes their own `wtgDispatch` class, then they will need to create their own `projectWtgDispatchInput` xml file as well.

**runTimeSteps**: The timesteps to run. This can be 'all', an integer that the simulation runs up till, a list
        of two values of the start and stop indices, or a list of indices of length greater than 2 to use directly. Defualt is 'all'. 

# Methods
**runWtgDispatch(self, newWtgP, newWtgQ, tIndex)**: This runs the [wind turbine dispatch](https://github.com/acep-uaf/GBSTools/wiki/wtgDispatch) and then checks the operating conditions of each wind turbine.

**getWtgPAvail(self, idx)**: This updates the power available from each wind turbine based on the simulation time step. 
