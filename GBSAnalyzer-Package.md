This package contains routines to analyze input and output data, convert units, and derive compliant data formats for the GBSModel Package requirements from other data, e.g., fuel and power curves. 

The package is organized into the following sub-packages:
* [CurveAssemblers](https://github.com/mmuellerstoffels/GBSTools/wiki/GBSAnalyzer-CurveAssemblers-Package): contains routines to develop smooth curves from input data such as data points for a wind power curve.
* [DataRetrievers](https://github.com/acep-uaf/GBSTools/wiki/GBSAnalyzer-DataRetrievers): contains routines to retrieve data from simulation input and output data files. 
* [DataWriters](https://github.com/acep-uaf/GBSTools/wiki/GBSAnalyzer-DataWriters): contains routines to write datafiles. 
* [PerformanceAnalyzer](https://github.com/acep-uaf/GBSTools/wiki/GBSAnalyzer-PerformanceAnalyzers): contains routines to get performance metrics and overall results from data files. 
* [UnitConverters](https://github.com/mmuellerstoffels/GBSTools/wiki/GBSAnalyzer-UnitConverters-Package): contains routines to do unit conversions, as well as to data corrections, e.g., volume to mass flow conversion corrected for temperature effects. 
* [internalUnitDefault](https://github.com/mmuellerstoffels/GBSTools/wiki/internalUnitDefault): is an xml file containing the units, scale, offset and datatype for each type of data used internally in the model. 