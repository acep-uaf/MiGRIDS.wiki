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



