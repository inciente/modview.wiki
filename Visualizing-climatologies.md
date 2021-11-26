Data visualization in modview begins with the extraction of data from a set of source files that are grouped under an observational object that can be loaded onto memory using the loader.assemble class. 

To describe the process of finding, loading, and visualizing data in modview, below is an example that uses the ARGO climatology. 

# Building an observational object
Observational objects group together many data files into one coherent structure that can be loaded onto memory using the loader.assemble class. Objects are defined by properties stored within two dictionaries **obj_id**`={'name':Climatology,'project':ARGO,'type':summary,'paths':**obj_paths**}` 