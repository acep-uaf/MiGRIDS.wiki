# Introduction
The input handler takes data files from the user, parses them according to input specifications and saves standard netCDF files with the data. The input data needs to be linked to componentDescriptor files. 

Figure 1 shows the general flow of the input handler. 

![Figure 1: Input Handler flow diagram. ](https://github.com/mmuellerstoffels/GBSTools/blob/master/GBSTool/Resources/documentationImages/GBS%20InputHandler.png)

# Functions 

## `readDataFile` 
### Description

`readDataFile` reads the input data files from the user and outputs a standardized data frame. It recieves 

### Inputs

`inputSpecification`: A string indicating the input format of the data. Currently the only recognized input is 'AVEC'. 

`fileLocation`: The directory where the data files are stored. It is either absolute or relative to the GBS project InputData directory. Default is the InputData directory. 

`fileType`: The file type of input data files. All files of this type will be read from the fileLocation directory. Default is 'csv'. 

`columnNames`: Is a list of column names (taken from the header in the input data files) that will be read and returned in the output. It can be a list of names of column indices. Note that indexing starts from 0. If not defined, all columns will be returned. 

`useNames`: Is a list of the same size as `columnNames`. It has a list of the variable names to be used instead of the names in the header from the files. These names must correspond to implementations of the componentDescriptor files. 

### Output

`df`: A pandas dataframe with the data read from the input files. 

## `getComponentDescriptor`

### Description

This function reads the xml component descriptor files and converts them to netCDF format

### Inputs

### Output

## `fixBadData`

### Description

This function compares the data that was read in the input files with the component parameters specified in the xml componentDescriptor files. 

### Inputs
`df`: A pandas dataframe with the data read from the input files.

`string`: path to set up directory with setup.xml

`string`: project name

### Output
`df`: dataframe of 'cleaned' data.
## `fixDataInterval`

### Description

This function upsamples the data to the desired measurement frequency. 

### Inputs

### Output

## `dataframe2netcdf` 

### Description

This function converts the dataframe to a netCDF format, including meta data from the componentDescriptor files. 

# Interfaces

### `inputDataInformationInterface.xml` : input data information
The [`inputDataInformationInterface.xml`](https://github.com/mmuellerstoffels/GBSTools/wiki/inputDataInformationInterface.xml) file implements is the template to enter information on how to process input data files.

