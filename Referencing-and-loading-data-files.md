The loader module in modview allows to reference and load bundled sets of data files in a memory-efficient way. In particular, the module's assemble class takes in dictionaries that link variables to filepaths and relevant methods for loading data onto memory only when numerical computations are strictly necessary. This way, modview.loader allows automoated access to all data involved in a given project without overwhelming memory. Generally, data variables will be saved as instances of either xr.DataArray or pd.DataFrame. 

Below are descriptions of major functions and classes in the loader module that will help you get started with your own data.

# Working with MATLAB .mat files
The class `loader.matfile` allows easy access to variables stored in MATLAB datafiles (extension .mat). To efficiently use this class, begin by defining the variables you're interested in loading, and noting whether any of them are stored within a matlab structure, which are somewhat equivalent to Python dictionaries and require special methods. 

**Create an instance of the matfile class** by specifying a filepath as `raw_data = loader.matfile('M5_sn107_long.mat)`. The object raw_data will now grant you access to all information stored within the .mat file. 

## Accessing data: the _read_var()_ methods
To **access strings or arrays stored as variables within the .mat file**, simply use the `read_var()` method passing strings with variable names as argument. For example you could do `temperature = raw_data.read_var('temperature')`. The resulting python object `temperature` will have a format that is automatically assigned by functions in scipy.io. **If the variables in question are matlab structures or cells, their information will not be easily accessible. **
 
### Data stored in structures and cells
The read_struct() and read_cell() methods automate access to data (strings, arrays, etc.) stored within matlab structures and cells. Structures are roughly equivalent to Python dictionaries (data accessed by key), while cells are somewhat similar to Python lists (data accessed by index). 

**Working with a structure**, you must call `read_struct()` specifying both the name of the structure and a list of variables within that you wish to extract. This will yield a Python dictionary whose items store the data requested. For example, we can create a Python dictionary `aqdp_py` to store variables from within the matlab structure 'aqdp' as: 
`aqdp_py = raw_data.read_struct('aqdp', ['yday','p','v1'])` 
Therefore, we will access individual arrays as aqdp_py['v1'] or aqdp_py['p']

Similarly, we may **extract items from a MATLAB cell** and store them within a Python list by doing `ensembles = raw_data.read_cell('ens_results',[0,2,3,6])`. Given that cell items are not identified by keys, individual items will only be accessible as `ensembles[index]`. 

# Assembling multiple datasources
Now that the basic loading and referencing methods have been described, we look at how multiple fileformats and variables can be bundled for easy access under a single Python object. 