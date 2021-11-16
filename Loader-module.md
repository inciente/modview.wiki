This module stores functions and classes necessary to load datasets onto Python environments and prepare them for worry-less analysis. Information here only flows one way: from the datafiles onto the Python environment. The goal is to allow for transparent processing and analyses, where results, bugs, and conclusions can always be tracked back to the original ungridded/unprocessed data.

Usage at this stage of development (November of 2021) mainly revolves around the classes **assemble** and **matfile**, which are described briefly below.

# class assemble
Instances of **assemble** gather all data related to one or more observational/modelling objects. For example, one can use **assemble** to load all components of a mooring (velocities, temperature, pressure, etc.) onto a single vessel where data formats are standardized. Specific instances are created using two dictionaries:
## dictionary obj_id
This dictionary identifies the ensemble of data sources that we wish to work with. It includes:
* _name_ identifies the ensemble
* _project_ relates it to a funded project or a specific line of research
* _type_ specifies what time of data is stored within the ensemble: mooring, model, shipboard, hybrid, etc.
* _limits_ is a dictionary that specifies the spacetime limits of data that we want to load (for example if we want to load 1 month from a year-long dataset, or only a specific depth range within a mooring).
A database containing the IDs for all data ensembles is currently being developed. This (sqlite) database is linked to a "datasource" table including all individual sets of observations and instrument records. The link is many-to-many, so that a single dataset or instrument can be used in an arbitrary number of different projects.

## dictionary obj_paths
This dictionary gathers all the datasources involved in a particular data ensemble. Keys in this dictionary identify particular instruments or types of models whose dict definitions are lists of filepaths from which to extract the corresponding data. 

# class matfile
This class identifies individual datafiles stored with the MATLAB format .mat. It simplifies extracting specific variables, navigating structures within the files, and translating certain dataformats (including datenum) to Python equivalents. 
