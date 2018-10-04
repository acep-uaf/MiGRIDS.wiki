# Introduction
Control module input xml files are used to pass parameters to the control modules being run in a simulation. For example, parameters in `projectNameSetxGenDispatch0Inputs.xml` would be passed to the module `genDispatch0` (in `genDispatch0.py`) assuming that the [projectNameSetxSetup.xml](https://github.com/acep-uaf/GBSTools/wiki/projectSetup-XML) indicated that `genDispatch0` was to be used instead of another generator dispatch such as `genDispatch1`, and where `projectName` and `x` are the project name and set identifier respectively. 

Each control module has 

Control module input files included are: 
* [projectGenDispatchInputs.xml](https://github.com/acep-uaf/GBSTools/wiki/GBSModel-Resources-Setup-projectGenDispatchInputs)
* [projectGenScheduleInputs.xml](https://github.com/acep-uaf/GBSTools/wiki/GBSModel-Resources-Setup-projectGenScheduleInputs)
* [projectEesDispatchInputs.xml](https://github.com/acep-uaf/GBSTools/wiki/GBSModel-Resources-Setup-projectEesDispatchInputs)
* [projectReDispatchInputs.xml](https://github.com/acep-uaf/GBSTools/wiki/GBSModel-Resources-Setup-projectReDispatchInputs)
* [projectTesDispatchIputs.xml](https://github.com/acep-uaf/GBSTools/wiki/GBSModel-Resources-Setup-projectTesDispatchInputs)
* [projectPredictLoadInputs.xml](https://github.com/acep-uaf/GBSTools/wiki/GBSModel-Resources-Setup-projectPredictLoadInputs)
* [projectPredictWindInputs.xml](https://github.com/acep-uaf/GBSTools/wiki/GBSModel-Resources-Setup-projectPredictWindInputs)
* [projectWtgDispatchInputs.xml](https://github.com/acep-uaf/GBSTools/wiki/GBSModel-Resources-Setup-projectWtgDispatchInputs)
* [projectGenMinSrcInputs.xml](https://github.com/acep-uaf/GBSTools/wiki/GBSModel-Resources-Setup-projectGetMinSrcInputs)