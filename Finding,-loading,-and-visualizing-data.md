Data visualization in modview begins with the extraction of data from a set of source files. These files listed within a database table and related to an "observational object" defined in another table. Ultimately, the contents of any one given object can be loaded onto memory using the loader.assemble class. 

To describe the process of finding, loading, and visualizing data in modview, below is an example that uses the ARGO climatology. We begin with a description of how this data will be referenced in databases. 

# Building an observational object
Observational objects are structures that group together many different datafiles to facilitate analysis and comparison between datasources. To load these groups of datafiles and use them, we must first define objects using the dictionaries **obj_id** and **obj_paths**. These dictionaries will be input to create an instance of the loader.assemble class. For the ARGO Climiatology (Roemmich & Gilson, 2014), this is

`obj_id ={'name':Climatology,'project':ARGO,'type':Global,'paths':**obj_paths**}
obj_paths ={'climatology':}` 

Where the dictionary **obj_paths** stores and classifies all datafiles associated to the observational object in question. 