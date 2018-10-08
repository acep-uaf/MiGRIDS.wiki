## `initiateProject`
### Description

Calls buildProjectSetup to generate a project directory.
### Inputs
**projectName**: [String] the name of the project.
**componentNames**: [String] the names of components (space delimited).
**componentDir**: [String] the pathto the project directory.
**setupDir**: [String] the setufile path.

### Outputs
None

## `fillProjectData`

### Description

Calls function to create project data files depending on what parameters are provided
Does not interact directly with User Interface but takes object containing relevent information passed
from user interface through controller.If setupInfo is none then csv files are assumed.
### Inputs
**projectDir**: [string] the directory that project data is saved in
**setupInfo**: [ModelSetupInformation] a model of setup information collected from the user interface.

### Outputs
    None

## `fillProjectDataFromCSV`

### Description

Fills in information about the project into the descriptor and setup xml files.

### Inputs
**projectDir**: [String] the directory containing information needed to generate the project xml files

### Outputs

xml files.


## `fillProjectDataFromUI`

### Description

Fills project xml files from a model object provided from the user interface.
Assumes the project has already been initialized through the UI and empty setup and component xml files exist.

### Inputs
**setupInfo**: [ModelSetupInformation] contains setup information attributes.

### Outputs

xml files.

## `buildComponentDescriptor`

### Description

   Builds component xml files for the specified components and saves 
    them in the specified directory.
### Inputs

**componentNames**: is a list of all components to be included in the simulation
**saveDir**: is where the generated component descriptor files will be saved

### Outputs
    xml files.

## `buildProjectSetup`

### Description

This builds a project setup xml file
### Inputs    
**componentNames**: [ListOfString] is a list of all components to be included in the simulation
**saveDir:** [string] is where the generated setup file will be saved'''
### Outputs
    xml files

## `createComponentDescriptor`


### Description

Build an empty descriptor file for a single component.
 Fill the descriptor file if a soup object is provided, otherwise use defaults.

### Inputs
**component**: [String] name of the component
**saveDir**: [String] directory to save the xml to
**soup**:[BeautifulSoup] if provided, soup tag values will determine xml values
### Outputs

[String] the name of the xml file created.


## `getUnits` 

### Description

    getUnits reads information about the input time series data from the projectSetup.xml file. 

### Inputs

**projectName**: [String] is used to get the name of the setup file, which is `fileName = projectName + 'Setup.xml'`

**projectDir**: is the location where the setup file is located
### Outputs

**headerNames**: the header names of columns in the input time series data files. Only the columns to be used by the model are named. 

**componentUnits**: the units corresponding to `headerNames` of the input data. 

**componentAttributes**: the attribute being measured, for example, `P` (power) 'WS` (wind speed) etc. The naming convention is listed in the 'netCDF Naming Conventions.pdf' file located in `GBSTool\Resources\Conventions`

**componentNames**: the names of the components, using the naming convention listed in the 'netCDF Naming Conventions.pdf' file located in `MicroGRIDS\Resources\Conventions`. For example `gen1` is used for the first diesel generator.

**newHeaderNames**: combines the `componentNames` and componentAttributes` into a unique name for that channel. For example, `gen1P`. 
