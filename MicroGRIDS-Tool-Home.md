# Overview of the Software Packages
The MicroGRIDS tool software is comprised of six distinct packages that interact to provide custom energy storage sizing for islanded hybrid-diesel microgrids. Each of the packages has their own wiki page and sub-pages to provide detailed information. Here, only an overview is given. 

![Major software packages and flow of data and control](https://github.com/mmuellerstoffels/GBSTools/blob/master/GBSTool/Resources/documentationImages/GBS%20Packages.png)

The above images shows the six major software packages and the flow of data (solid lines) and control (dashed lines). 

![Typical System Flow](https://github.com/mmuellerstoffels/GBSTools/blob/master/GBSTool/Resources/documentationImages/GBSToolFlow%20-%20Conceptual%20-%20Page%201.png)

The above flow chart shows the typical flow through the major functional packages, without utilizing the  GBSInputHandler Package, which initially deals with incoming data and project setup into the GBSProject folder. The GBSProject folder is the repository for project specific input and output data. 

## GBSInputHandler Package
This package handles data sources and ensures proper conversion to defined netCDF format for further formatting. It acts as an interface between any kind of reasonable data source format and the internal format for data handling. The package may call upon `GBSAnalyzer` routines to use statistical and numerical tools to fix data issues. 

## GBSModel Package
This package contains the main time-series energy balance model. Sub-packages contain component and control descriptions for various units, dispatch controllers, etc. 

## GBSAnalyzer
The [GBS Analyzer Package](https://github.com/mmuellerstoffels/GBSTools/wiki/GBSAnalyzer-Package) contains routines to analyze input and output data, convert units, and to develop data compliant with model resolution requirements, e.g., fuel and wind power curves based on simpler inputs. 

## GBSOptimizer

## GBSUserInterface

## GBSController
