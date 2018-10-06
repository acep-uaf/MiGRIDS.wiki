# Introduction
The input handler takes data files from the user, parses them according to input specifications and saves standard netCDF files with the data. The input data needs to be linked to component Descriptor files. An example of the process can be found in runDataImport.py.

Figure 1 shows the general flow of the input handler. 

![Figure 1: Input Handler flow diagram. ](https://github.com/mmuellerstoffels/GBSTools/blob/master/GBSTool/Resources/documentationImages/GBS%20InputHandler.png)

The GBSInputHandler package consists of 5 main operations:

* A project needs to be initiated to establish the appropriate file structure through [initiateProject](https://github.com/acep-uaf/GBSTools/wiki/GBSInputHandler-initiate).

* Data gets loaded in its raw form depending on input formats specified [mergeInputs](https://github.com/acep-uaf/GBSTools/wiki/GBSInputHandler-Data-Import).

* Missing or bad data needs to get replaced with good data [fixBadData](https://github.com/acep-uaf/GBSTools/wiki/GBSInputHandler-Fix-Data). When possible data from another time period is used to replace bad data. If replacement data is not available new data is simulated.

* The records need to be either up sampled or down sampled to the desired time step used in the GBSModel package [fixDataInterval](https://github.com/acep-uaf/GBSTools/wiki/GBSInputHandler-Fix-Date-Interval).

* Once the input dataframe is generated a netcdf file is required for each column of data [dataframe2netcdf](https://github.com/acep-uaf/GBSTools/wiki/GBSInputHandler-netcdf).


(https://github.com/mmuellerstoffels/GBSTools/wiki/inputDataInformationInterface.xml) file implements is the template to enter information on how to process input data files.

