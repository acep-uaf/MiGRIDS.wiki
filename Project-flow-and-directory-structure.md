# Project Directory Structure

## GBSTools/GBSProjects/ProjectName/InputData:
### /Components: 
All specific xml component descriptor files. For example, 'gen0Descriptor.xml'. These are created by running the function `fillProjectData.py`. This grabs user inputs from the `/Setup/UserInput` directory. 

### /Setup: 
Has the project setup xml file. This is created by running the function `fillProjectData.py`. This grabs user inputs from the `/Setup/UserInput` directory. 

### /Setup/UserInput:
This contains all the csv files currently used by `fillProjectData.py` to populate the xml file used as inputs to run the simulations and by `runDataImport` to import data from the input data files. These will be replaced by the GUI at some point. The files include
* componentInformation: a list of components and their power levels. This is used to fill the `componentsNames` tag of the `projectSetup.xml` file. 
* generalTagInformation: a list of tags, attributes and their values to fill into the `projectSetup.xml` file. 
* timeSeriesInformation: connects columns in input data files with components specified in the `componentInformation` file. (Maybe this could be ported over to `componentInformation.csv`)
* `componentInformation.csv`: These have tag, attribute and value information to fill into the xml component descriptor files (save in `/Components`). For example `ees0TagInformation.csv`. 

### /TimeSeriesData/RawData:
Contains the raw timeseries files. 

### /TimeSeriesData/ProcessedData: 
Contains the processed time-series data files. These are created by running `runDataImport.py`. These are used to run the simulations. 

## GBSTools/GBSProjects/ProjectName/OutputData:
### /SetX:
Contains the setup and output data for a set of simulations. `X` refers to the set number. Files include:
* `ProjectNameSetXAtributes.xml`: This file contains the changes to attributes in the xml component descriptor files in the project input (`GBSTools/GBSProjects/ProjectName/InputData/Components`) will be run for this set of simulations. Multiple values can be given for each attribute. It also lists changes to the xml project setup file (located in `GBSTools/GBSProjects/ProjectName/InputData/Setup`). Multiple values are not allowed to vary between simulations in one set. Multiple values are allowed when it is required by the attribute, such as `componentNames`. Running the function `generateRuns.py` will generate a set of simulation runs using the information in this file. 
* `setXComponentAttributes.db`: Running `generateRuns.py` will generate this SQL database with the table `compAttributes`. The columns in the table correspond to the component attributes that were changed from the base case values listed in the xml component descriptor files in `GBSTools/GBSProjects/ProjectName/InputData/Components`. The rows correspond to the run number. Each row has the values used for the attributes that are different from base case. 

### /SetX/RunY/Components:
This contains the xml descriptor files for the components used in 


