This package is a subset of the [**GBSModel Package**](https://github.com/mmuellerstoffels/GBSTools/wiki/GBSModel-Package) and contains resources to setup the model. 

There are the following subpackages:
* [Components](https://github.com/mmuellerstoffels/GBSTools/wiki/GBSModel-Resource-Components-Package), which contains descriptor interfaces and implementations for power system components
* [Setup](https://github.com/acep-uaf/GBSTools/wiki/GBSModel-Resources-Setup), which contains the interfaces containing input information for components and simulation modules. 

# Implementation
Multiple XML files are used to determine which components and control modules are run in the simulations as well as their input configuration values. The following diagram shows how these files relate to each other.  When setting up a project,[project setup](https://github.com/acep-uaf/GBSTools/wiki/projectSetup-XML) and [Control module input](https://github.com/acep-uaf/GBSTools/wiki/GBSModel-Resources-Setup-projectControlModuleInputs) xml files are placed in the `projectName/InputData/Setup` directory and [Component descriptor](https://github.com/acep-uaf/GBSTools/wiki/GBSModel-Resource-Components-Package) xml files are placed in the `projectName/InputData/Components` directory. These represent the base case that can be modified in each set of simulations.  

When creating a set of simulations to run, a [set attributes](https://github.com/acep-uaf/GBSTools/wiki/projectSetAttributes-XML) xml file is placed in `projectName/OutputData/Setx` where `x` is the set identifier, for example `Set0`. This file contains any changes to the default values in the xml files saved in the `projectName/InputData` directory. When [generateRuns.py](https://github.com/acep-uaf/GBSTools/wiki/generateRuns) is run, it will copy and make changes to the input xml files and place them in `projectName/OutputData/Setx/Setup` and `projectName/OutputData/Setx/Runy/Components`, where `y` is the simulation run number. A set of simulations will contain as many runs as there are unique combination of changes to the default [component descriptor files](https://github.com/acep-uaf/GBSTools/wiki/GBSModel-Resource-Components-Package). 

After generating simulation runs, [runSimulation.py](https://github.com/acep-uaf/GBSTools/wiki/runSimulation) is run to run the simulations. See the [Project flow and directory structure](https://github.com/acep-uaf/GBSTools/wiki/Project-flow-and-directory-structure) page for more information on setting up and running simulations in a project. 

![A diagram showing the relationship between setup xml files.](https://github.com/acep-uaf/GBSTools/blob/master/GBSTool/Resources/documentationImages/Setup%20xml%20files%201.png)
