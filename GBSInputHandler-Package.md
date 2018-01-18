# Introduction
The input handler takes data files from the user, parses them according to input specifications and saves standard netCDF files with the data. The input data needs to be linked to componentDescriptor files. 

Figure 1 shows the general flow of the input handler. 

![Figure 1: Input Handler flow diagram. ](https://github.com/mmuellerstoffels/GBSTools/blob/master/GBSTool/Resources/documentationImages/GBS%20InputHandler.png)

# Functions 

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

`units`: A list of the updated units for each column of the data frame. 

`scale`: A list of the scaling used for each column of the data frame. The column values are multiplied by the scale to get the true values. For example, with a scale of 0.001, the column would have to be multiplied by 0.001 to get the true values. 

`offset`: A list of the offsets used for each column. The offset is added to the column values to get the true values. 

## `fixBadData`

### Description

This function replaces data that is considered erroneous based on comparison with the component parameters specified in the xml component Descriptor files. Values that are beyond the limits specified for a component are replaced using linear interpolation of the nearest surrounding values. Blocks of data that have repeated values are replaced with blocks of data having a similar distribution based on a Two-sample Kolmogorov-Smirnov test of the surrounding data and subsets of these data at a prior sampling time. If no similar distributions are found linear interpolation is used to replace blocks of repeated values that have fewer than 20 missing values.  

### Inputs
`df`: A pandas dataframe with the data read from the input files sorted in chronological order.

`setupDir`: Path to set up directory with setup.xml.

`componentList`: A list of components in the dataframe.

### Output
`df`: A dataframe of 'cleaned' data.

'baddata': A dictionary of bad records.

'baddata.log': a log file of data that has been replaced.

'compare_data.pdf': A pdf showing graphical comparison of raw and fixed dataframes.

'fixed_data.pkl': A copy of the fixed dataframe that can be unpickled and turned into netcdf files.

## `fixDataInterval`

### Description

This function upsamples or downsamples the data to the desired measurement frequency. Values between sampling events will be replaced using linear interpolation. Large blocks of missing data generated through upsampling are filled with subsets of data from elsewhere in the dataset. 

### Inputs
'df' A dataframe of clean data in which datetime is in the first column and all other columns are to be upsampled.

'interval' A string specifying the desired sampling interval following pandas time interval specifications. Interval is a string with time units. (i.e. '30s' for 30 seconds, '1T' for 1 minute)

### Output
'df' A dataframe that is either upsampled or downsampled based on the specified input time interval and original sampling interval.

## `dataframe2netcdf` 

### Description

This function converts the dataframe to a netCDF format, including meta data from the componentDescriptor files. 

### Inputs

`df`: Is the data frame to be converted to netCDF. The first channel must be the timestamps. Timestamps must be in Unix time. 

`units`: Is a list of the units for each channel of the dataframe except for the timestamps. 

`scale`: Is a list of the scaling used on each channel, other than the timestamps. 

`offset`: Is a list of the offsets used on each channel, other than the timestamps. 

`varnames`: If different names for the netCDF files are desired, this is a list of those names. 

`saveLocation`: Where to save the netCDF files. If this is left empty, the user will be prompted to select a location. 

# Interfaces

### `inputDataInformationInterface.xml` : input data information
The [`inputDataInformationInterface.xml`](https://github.com/mmuellerstoffels/GBSTools/wiki/inputDataInformationInterface.xml) file implements is the template to enter information on how to process input data files.

