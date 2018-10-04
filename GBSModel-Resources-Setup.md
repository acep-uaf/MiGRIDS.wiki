# Introduction
Multiple XML files are used to which components and control modules are run in the simulations as well as their input configuration values. The following diagram shows how these files relate to each other.  In the `projectName/InputData/Setup` directory of a project there are: 
* [projectSetup.xml](https://github.com/acep-uaf/GBSTools/wiki/projectSetup-XML)
* [Control module input xml files](https://github.com/acep-uaf/GBSTools/wiki/GBSModel-Resources-Setup-projectControlModuleInputs)
In the `projectName/InputData/Components` directory of a project there are: 
* [Component descriptor files](https://github.com/acep-uaf/GBSTools/wiki/GBSModel-Resource-Components-Package)
When creating a set of simulations to run a [projectSetAttributes.xml](https://github.com/acep-uaf/GBSTools/wiki/projectSetAttributes-XML) file is created in the `projectName/OutputData/Setx` directory, where `x` is the set number.  

are located in the  that determine 

![A diagram showing the relationship between setup xml files.](https://github.com/acep-uaf/GBSTools/blob/master/GBSTool/Resources/documentationImages/Setup%20xml%20files%201.png)

# Files
* [projectSetup.xml](https://github.com/acep-uaf/GBSTools/wiki/projectSetup-XML)
* [projectSetAttributes.xml](https://github.com/acep-uaf/GBSTools/wiki/projectSetAttributes-XML)