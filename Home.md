Welcome to the modview wiki!

Let us begin with a software development plan. We will add methods and functionality descriptions later on as development continues. 
# Software development plan
## Introduction modview will be a Python package designed to facilitate analyses of gridded model output and direct comparison to direct observations for climate, oceanographiy, and atmospheric applications.

## Project needs
The software package will have to include interfaces that load datafiles in many formats including: mat, netcdf, csv, and JSON. matfiles and netcdf will be our initial priorities. Each one of these datafiles will correspond to either (1) output from a numerical model, (2) latlon-gridded remote sensing methods, (3) gridded in-situ observations, or (4) raw/pointwise observations from sets of deployed instruments/remote sensors. Ideally, all (1,2,3,4) datatypes may be loaded from whichever file extension, but (1,2) will most commonly come from netcdf, while (3,4) will often be stored in matfiles, and less often in JSON and csv or other text-based formats.

Functionalities for visualization, analysis, and comparison will require sufficient abstraction and versatility to be used with combinations of (1,2,3,4) datatypes. They will also have to import and call independent python modules and packages.

Abbreviations and symbols: In this document, we will use many concrete examples of measurements and datasets. Some common abbreviations and variables are (tbd)

## Development phases 
### (a) Write data-loading functions: 
data is loaded into Python as xarray/pandas objects and identified by daPtatypes (1,2,3,4). This will make datasets available to be used by all other functions and classes in modview. In the medium future, this will have to include an interface to query filenames and filepaths from a dataset inventory database. 
### (b) Create separate classes for (1,2,3,4) datatypes: 
These classes will be initialized by init() functions that define and store all the information necessary to use relevant data-loading functions. Datatype-specific functionalities will be stored inside each datatype's class. 
### (c)Develop visualization module: 
functions that interact with methods in datatype classes and other modules to make plots including data from numerous sources. 
### (d) Develop inter-dataset mapping functions: 
these functions can be stored as global functions within the script defining all datatypes. Their purpose will be to retrieve the essential identifiers of class objects and find the indices (in x,y,z,t) that link in-situ data with observations. 
### (e) Map-viz interface: 
Once inter-dataset mapping functions are ready, the visualization module will need to interface with it and create new types of inter-dataset comparison figures.

## Objectives 
We want modview to streamline scientific research by 
1. minimize the time and effort spent preparing datasets for analysis 
2. remove loading functionalities from analysis software in order to streamline the inclusion of multiple dataset versions in every step of research 
3. expedite the use of external modules for timeseries, statistical, and dynamic analyses.

## Resources
Existing software modules developed by Noel, such as "aqdpturb.py" and "PISTON_Data.py" include classes that can serve as starting points for some of the datatype classes (1,2,3,4). Currently, some of the methods in these modules are dataset-specific, so they include data-loading functions that can help develop (a) and ensure compatible with datatype classes. 
Some examples of multi-dataset visualizations using matplotlib, xarray, pandas, and cartopy are also available.