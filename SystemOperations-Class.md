The `SystemsOperations` class is used to load the required files and run one simulation.  The output data from the simulation is stored in the internal `SystemOperations` object. 

# Input Variables
**timeStep:** the length of time steps the simulation is run at in seconds.

**runTimeSteps**: the timesteps to run. This can be 'all', an interger that the simulation runs up till, a list
        of two values of the start and stop indices, or a list of indices of length greater than 2 to use directly.

**loadRealFiles**: list of the paths to netCDF files that add up to the full real load

**loadReactiveFiles**: list of the paths to netCDF files that add up to the full reactive load. This can be left empty. The simulation is not currently set up to run reactive loads. 

**predictLoad**: This is a class that is called when the online generating combination is being changed. It predicts what the load will be in the near future for the purpose of deciding what size of generating units to bring online. If a user defines their own load predicting class, it is the path and filename of the class used to predict short term (several hours) future load. Otherwise, it is the name of the dispatch filename included in the software package. Options include: [predictLoad0](https://github.com/acep-uaf/GBSTools/wiki/predictLoad0.py). If a user creates their own function, it must follow the input and outputs described in [predictLoad0](https://github.com/acep-uaf/GBSTools/wiki/predictLoad0.py). 

**loadDesciptor**: The [xml descriptor file](https://github.com/acep-uaf/GBSTools/wiki/loadDescriptor.xml-:-Generic-Load) that describes the load to be used in the simulation. 

**predictWind**: This is a class that is called when the online generating combination is being changed. It predicts what the available wind power will be in the near future for the purpose of deciding what size of generating units to bring online. If a user defines their own wind predicting class, it is the path and filename of the class used to predict short term (several hours) future available wind power. Otherwise, it is the name of the dispatch filename included in the software package. Options include: [predictWind0](https://github.com/acep-uaf/GBSTools/wiki/predictWind0.py) and [predictWind1](https://github.com/acep-uaf/GBSTools/wiki/predictWind1.py). If a user creates their own function, it must follow the input and outputs described in either of those classes. 

**getMinSrcFile**: The path to the class that determines the minimum amount of spinning reserve capacity (SRC) required at each timestep in the simulation. Options included in the software package include: [getMinSrc0](https://github.com/acep-uaf/GBSTools/wiki/getMinSrc0.py). A user can also write their own class. It needs to follow the instructions listed in [getMinSrc0](https://github.com/acep-uaf/GBSTools/wiki/getMinSrc0.py). 

**reDispatchFile**: The path to the class that dispatches the renewable energy in the grid. Options included in the software package include: [reDispatch0](https://github.com/acep-uaf/GBSTools/wiki/reDispatch0.py) and [reDispatch1](https://github.com/acep-uaf/GBSTools/wiki/reDispatch1.py). A user can also write their own class. It needs to follow the instructions listed in either [reDispatch0](https://github.com/acep-uaf/GBSTools/wiki/reDispatch0.py) or [reDispatch1](https://github.com/acep-uaf/GBSTools/wiki/reDispatch1.py). 

**loadReactive**: the net cdf file with the reactive load time series

**genIDS**: list of generator IDs, which should be integers

**genP**: list of generator real power levels for respective generators listed in genIDS

**genQ**: list of generator reactive power levels for respective generators listed in genIDS

**genDescriptor**: list of generator descriptor XML files for the respective generators listed in genIDS, this should be a string with a relative path and file name, e.g., /InputData/Components/gen1Descriptor.xml

**wtgIDS**: list of wtg IDs, which should be integers

**wtgP**: list of wtg real power levels for respective wtg listed in genIDS

**wtgQ**: list of wtg reactive power levels for respective wtg listed in wtgIDS

**wtgStates**: list of wind turbine operating states 0 - off, 1 - starting, 2 - online.

**wtgDescriptor**: list of generator descriptor XML files for the respective generators listed in genIDS, this should be a string with a relative path and file name, e.g., /InputData/Components/wtg1Descriptor.xml

**eesIDS**: list of integers for identification of Energy Storage units.

**eesSOC**: list of initial state of charge.

**eesState**: list of the initial operating state, 0 - off, 1 - starting, 2 - online.

**eesDescriptor**: list of relative path and file name of eesDescriptor-files used to populate static information.

**eesDispatch**: If a user defines their own dispatch, it is the path and filename of the dispatch class used
to dispatch the energy storage units. Otherwise, it is the name of the dispatch filename included in the software package. Options include: eesDispatch0. The class name in the file must be 'eesDispatch'