# Introduction
The input handler takes data files from the user, parses them according to input specifications and saves standard netCDF files with the data. The input data needs to be linked to component Descriptor files. 

Figure 1 shows the general flow of the input handler. 

![Figure 1: Input Handler flow diagram. ](https://github.com/mmuellerstoffels/GBSTools/blob/master/GBSTool/Resources/documentationImages/GBS%20InputHandler.png)
# Functions 

### Outputs

Dictionary : a dictionary with the new records added.

## `buildComponentDescriptor`

### Description

   Builds component xml files for the specified components and saves 
    them in the specified directory.
### Inputs

    componentNames is a list of all components to be included in the simulation
    saveDir is where the generated component descriptor files will be saved

### Outputs
xml files.

## `buildProjectSetup`

### Description

This builds a project setup xml file
### Inputs    
    `componentNames` [ListOfString] is a list of all components to be included in the simulation
    `saveDir` [string] is where the generated setup file will be saved'''
### Outputs
    xml files

## `createComponentDescriptor`


### Description

Build an empty descriptor file for a single component.
 Fill the descriptor file if a soup object is provided, otherwise use defaults.

### Inputs
    `component` [String] name of the component
    `saveDir`[String] directory to save the xml to
    `soup`[BeautifulSoup] if provided, soup tag values will deterimin xml values
### Outputs

    [String] the name of the xml file created.


## `dataframe2netcdf` 

### Description

This function converts the dataframe to a netCDF format, including meta data from the componentDescriptor files. 

### Inputs

`df`: Is the data frame to be converted to netCDF. The index must be a datetime index.

'components': a list of Component objects

`saveLocation`: Where to save the netCDF files. If this is left empty, the user will be prompted to select a location. 

## `fillProjectData`
--------------------------------------

### Description

Calls function to create project data files depending on what parameters are provided
Does not interact directly with User Interface but takes object containing relevent information passed
from user interface through controller.If setupInfo is none then csv files are assumed.
### Inputs
    `projectDir` [string] the directory that project data is saved in
    `setupInfo` [ModelSetupInformation] a model of setup information collected from the user interface.

### Outputs
    None

## `fillProjectDataFromCSV`

### Description

Fills in information about the project into the descriptor and setup xml files.

### Inputs
    `projectDir` [String] the directory containing information needed to generate the project xml files

### Outputs

xml files.


## `fillProjectDataFromUI`


### Description

Fills project xml files from a model object provided from the user interface.
Assumes the project has already been initialized throught the UI and empty setup and component xml files exist.

### Inputs
    `setupInfo` [ModelSetupInformation] contains setup information attributes.

### Outputs

xml files.

## `findDataDateLimits`


### Description

Reads the runTimeSteps value in the setup xml and returns the value string

### Inputs
    `setupXML` the path to the project setup xml file.

### Outputs

    [string] string value of multiple space sepearted dates

## `fixBadData`

### Description

This function replaces data that is considered erroneous based on comparison with the component parameters specified in the xml component Descriptor files. Values that are beyond the limits specified for a component are replaced using linear interpolation of the nearest surrounding values. Blocks of data that have repeated values are replaced with blocks of data having a similar distribution based on a Two-sample Kolmogorov-Smirnov test of the surrounding data and subsets of these data at a prior sampling time. If no similar distributions are found linear interpolation is used to replace blocks of repeated values that have fewer than 20 missing values.  

### Inputs
`df`: A pandas dataframe with the data read from the input files sorted in chronological order.

`setupDir`: Path to set up directory with setup.xml.

`listOfComponents`: A list of Components in the dataframe.

`runTimeSteps`: the unit to up or down sample the data into.

### Output

## `fixDataInterval`

### Description

This function upsamples or downsamples the data to the desired measurement frequency. Values between sampling events will be replaced using linear interpolation. Large blocks of missing data generated through upsampling are filled with subsets of data from elsewhere in the dataset. 

### Inputs
'data' A DataClass object with dataframe of clean data in which datetime is the row index and all other columns will be up or downsampled.

'interval' A string specifying the desired sampling interval following pandas time interval specifications. Interval is a string with time units. (i.e. '30s' for 30 seconds, '1T' for 1 minute)

### Output
'data' A DataClass object in which the cleaned dataframe is now either upsampled or downsampled based on the specified input time interval and original sampling interval.


## fixDataIntervalTransitionMatrix 

Not currently implemented.


## `getSetupInformation`

### Description

Modifies the ModelSetupInformation object based on tags in the setup xml

### Inputs
    `setupXML` [String] path to a setup xml file
    `setupInfo` [ModelSetupInformation] model to be updated

### Outputs
Modeifies an exiting xml file.


## `getUnits` 

### Description

`getUnits` reads information about the input time series data from the projectSetup.xml file. 

### Inputs

`projectName`: is used to get the name of the setup file, which is `fileName = projectName + 'Setup.xml'`

`projectDir`: is the location where the setup file is located
### Outputs

`headerNames`: the header names of columns in the input time series data files. Only the columns to be used by the model are named. 

`componentUnits`: the units corresponding to `headerNames` of the input data. 

`componentAttributes`: the attribute being measured, for example, `P` (power) 'WS` (wind speed) etc. The naming convention is listed in the 'netCDF Naming Conventions.pdf' file located in `GBSTool\Resources\Conventions`

`componentNames`: the names of the components, using the naming convention listed in the 'netCDF Naming Conventions.pdf' file located in `GBSTool\Resources\Conventions`. For example `gen1` is used for the first diesel generator.

`newHeaderNames`: combines the `componentNames` and componentAttributes` into a unique name for that channel. For example, `gen1P`. 


## `initiateProject`

### Description

Calls buildProjectSetup to generate a project directory.
### Inputs
    `projectName` [String] the name of the project.
    `componentNames` [String] the names of components (space delimited)
    `componentDir` [String] the pathto the project directory.
    `setupDir` [String] the setufile path.
### Outputs
None


## `isInline`

### Description

checkDataGaps looks for gaps in the timestamp index that is greater than the median sampling interval new records will have NA for values.

### Inputs
    `s` [pandas.Series] the series to evalutate

### Outputs
    [pandas.Series] series with gaps filled with NA


## `makeSoup`


### Description

makes either a blank template soup or filled soup from existing component descriptor file
assumes the component type is the first three characters of the component string.

### Inputs
    `component` [String] the name of a component.
  `saveDir` [String] the directory  to save to.

### Outputs
     BeautifulSoup object based on specified component descriptor file.

## `mergeInputs` 


### Description

reads input files and merges them into a single dataframe

### Inputs
    `inputDictionary` a dictionary of input informatino pertaining to a set of files that will be imported. Input dictionary must contain a fileLocation attribute, fileType, headerNames, newHeaderNames, componentUnits,
### Outputs
    pandas.DataFrame a dataframe of resulting imports.
    List of components in the resulting dataframe.

## `processInputDataFrame`

### Description

makes sure dataframes to be merged have the same input types.

### Inputs
    `inputDict` [Dictionary] consting of date and time column names and formats

### Outputs
    pandas.Dataframe: a formatted dataframe

## `readAllAvecTimeSeries`

### Description

Cycles through a list of files in the AVEC format and imports them into a single dataframe.: 


### Inputs

    `inputDict` [Dictionary] with attribute of fileName and attributes needed in readAvecCSV (see below).
### Outputs
    pandas.DataFrame with data from all input files.
## `badDictAdd` 

### Description

Adds record information to a dictionary of bad record information

### Inputs
 
    `component` string indicating what component the bad data value is associated with.

    `currentDict` the dictionary to add the new information to.

    `msg` a string message associated with why the record is being added.

    `loi` a list of indexes being added to the dictionary.


## `readAvecCsv` 

### Description

Reads a single csv file formatted in the AVEC style

### Inputs

    `inputDict`[Dictionary] with attributes: fileName,fileLocation,columnNames,useNames,componentUnits, dateColumnName, dateColumnFormat, timeColumnName, dst

### Outputs

    pandas.DataFrame of the csv data.

## `readDataFile` 
### Description

`readDataFile` reads the input data files from the user and outputs a standardized data frame.

### Inputs

`inputSpecification`: A string indicating the input format of the data. Currently the only recognized input is 'AVEC'. 

`fileLocation`: The directory where the data files are stored. It is either absolute or relative to the GBS project InputData directory. Default is the InputData directory. 

`fileType`: The file type of input data files. All files of this type will be read from the fileLocation directory. Default is 'csv'. 

`columnNames`: Is a list of column names (taken from the header in the input data files) that will be read and returned in the output. It can be a list of names of column indices. Note that indexing starts from 0. If not defined, all columns will be returned. 

`useNames`: Is a list of the same size as `columnNames`. It has a list of the variable names to be used instead of the names in the header from the files. These names must correspond to implementations of the componentDescriptor files. 


`componentUnits`: Is a list of the units corresponding to the `columnNames` for the input data. It is used to convert the data to the standard units used internally in the model. 

`componentAttributes`: Is the attribute being measured, for example, `P` (power) 'WS` (wind speed) etc. The naming convention is listed in the 'netCDF Naming Conventions.pdf' file located in `GBSTool\Resources\Conventions`


### Output

`df`: A pandas dataframe with the data read from the input files. 

`listOfComponents` : A list of Components including names, units, attribute, scale and offset.

## `readWindData`

### Description

Imports all MET data files in a folder and converts parameters to a dataframe.
### Inputs
   `InputDict` [Dictionary] a dictionary containing file location, datetime and channel information.
### Outputs
    [Dictionary] a dictionary of files that were read.
  [pandas.DataFrame] the resulting dataframe of values is returned.

## `writeXmlTag` 

### Description

Writes a value to a specified tag and attribute within an xml file.

### Inputs
    `fileName`[String] name of the xml to write
    `tag` [String] tag to write
    `attr` [String] attribute to write
    `value` [String] value to write
    `fileDir` [String] path to xml file

### Outputs
    None

# Classes

  ##  'Component':
### Description A class that bundles component attributes into a single object and provides methods for scaling a dataframe to match the components scale and conversion to a dictionary for passing to dataframe2netCDF function.
#### attributes
        units: A list of the updated units for each column of the data frame. 
        scale: A list of the scaling used for each column of the data frame. The column values are multiplied by the scale to get the true values. For example, with a scale of 0.001, the column would have to be multiplied by 0.001 to get the true values. 
        offset: A list of the offsets used for each column. The offset is added to the column values to get the true values. 
        scaleData: A method to scale values in a dataframe to each components scale and offset specification
 #### methods    
        toDictionary: Collects all component attributes into a dictionary.
## `DataClass`
### Description
The DataClass object has original raw timeseries data, fixed data, a dictionary of baddata, list of each type of components [load, environemnt, power] and methods for viewing, manipulating and archiving data. 
#### Attributes
    raw : The original input timeseries dataframe

    fixed: A list of pandas.DataFrames consisting of cleaned versions of the timeseries dataframe in which gaps in data collection or invalid values have been replaced. The original dataframe gets split into multiple dataframes where ever data gaps could not be replaced. 

    baddata: A dictionary of bad records consisting of the reason the record was invalid and a list of time indices of the invalid records for each type of bad record.
     
    powerComponents: A list of the components producing kw's. The sum output of these components is used to evaluate the total power output of the system.

### methods
`summarize`
prints basic statistics describing raw and fixed data

`fixGen` 
replaces missing generator data.
#### Inputs
    componentList: list of strings identifying which components are being used. 

`visualize` 

Generates a plot of raw versus fixed data total combined power for all power components

`preserve`

Creates a pickle object of the current state of the DataClass

'totalPower`

Sums all power components into a column named 'total_p'

`removeAnomolies`

Removes outlier data based on a specified acceptable standard deviation.

### Inputs
    stdnum: integer specifying the acceptable number of standard deviations

`fixOfflineData`

Identifies when data collection was offline and replaces missing/bad values with data from another time period. If there is more than one year of data in the dateframe, data from time period in previous or following years will be prioritized as replacement values. If there is only a single year of data, only time periods up to 2 weeks can be replaced.

### Inputs
    columnsToReplace: a list of columns that will receive replacement values.
    groupingColumn: group ids for all groups of missing/bad records.
#### Outputs
     pandas.DataFrame with bad values replaced.

`truncateData` 
Reduces the dataframes in 'fixed' data to be within a specified time period based on runTimeSteps attribute specified in the setup.xml file.

`identifyGenColumns`
Identifies which columns in a dataframe are generator columns based on the column name.

#### Inputs
    componentList: a list of names of components to evaluate.
#### Outputs
    List: Returns a list of component names.
# Interfaces

### `inputDataInformationInterface.xml` : input data information
The [`inputDataInformationInterface.xml`](https://github.com/mmuellerstoffels/GBSTools/wiki/inputDataInformationInterface.xml) file implements is the template to enter information on how to process input data files.

