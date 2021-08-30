# What is a data-loading function?

These are python methods that take a filepath as input, along with some information about the data stored in that local address. That extra information (such as fileformat, datatype, and many others) is used to make decisions about how to load the data and how to store it best. 

Some common file formats are: 
- NETCDF (for models and remote sensing output)
- matfiles (mostly for observations)

Once data is loaded, it will always be returned in one of the following formats: 
- Dictionaries storing multiple pandas dataframes or numpy arrays 
- XArray datasets
- - - _For some examples on how data is loaded and re-packaged into dictionaries or xr.datasets, see functions "create_SIO1", "get_shipboard" and classes "CruiseLeg" in DataFinder/PISTON_Data.py or "VelMeas" and "grid" in mixsea/mixsea/aqdpturb.py_.