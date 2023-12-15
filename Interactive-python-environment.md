On this page:  

* [Enter the environment](#markdown-header-enter-the-environment) 

* [Execute scripts](#markdown-header-execute-scripts) 

* [An example](#markdown-header-an-example)  

---

# Enter the environment #
You can enter the interactive python environment in cori for interfacing with the database via [`pymongo`](https://api.mongodb.com/python/current/api/index.html) package.

`python3 –i mgk_py_interface.py -A loginpass.pkl`  

Be aware of not overwritting the global variables: **`Docs, Keys, Docs_L, Keys_L, Docs_ex, Keys_ex, file_related_keys, file_related_docs`, `_troubled_runs`, `__version__` **.  

Current utility functions are: 
 
  * `get_oid_from_query(db, collection, query)`  
     Get the objectid in the **collection** of **db** returned from **query**. It returns a list.  
 
  * `load(db, collection, query, projection={'Meta':1, 'gyrokinetics':1, 'Diagnostics':1}, getarrays=True)`
     Load the returned **list** of dictionaries from **query** in the **collection** of **db** into ram. It returns a list. For example,  `a = load(mgk_fusion, mgk_fusion.LinearRuns, {"gyrokinetics.code.parameters.kymin": {"$lt": 20}})`. Double quotes around field names in the query are necessary. This function will NOT load actual files (such as nrg, magn_geometry or other files listed in the `Files` category.)

  * `get_file_by_id(db, collection, objId, key)`  
    The function will load into ram a file in `File` category specified with key and belonging to record with `_id` specified by objId.  For example, 
  `a = get_file_by_id(mgk_fusion, mgk_fusion.NonlinRuns, ObjectId("5ef23d8fcc84f3d3245eef90"),'magn_geometry')`  
will load the magn_geometry file subject to record with `_id`:`ObjectId("5ef23d8fcc84f3d3245eef90")` from the nonlinear collection in current database as a long string a. Users then can parse it with their own tools.
  
  * `diag_plot_from_query(db, collection, query, projection={'Meta':1, 'Diagnostics':1}, diag=[], save_fig = True, save_dir = './')`    
     Make diagnostic plots with diagnostic names specified in **diag** with records returned from **query**. Available key to include are: *Flux spectra*, *Amplitude Spectra*, *Shearing Rate*, *Frequency Growth Rate*, *Contours*, *Ballamp*, *Cross Phase*. If you set diag = 'all', 'All' or 'ALL', all available diagnostic plots will be made.    

  * `download_from_query(db, collection, query, destination='./')`  
     Download files to **destination** with **query** from collection in db.  

Current db is **mgk_fusion**, collection is either **mgk_fusion.LinearRuns** or **mgk_fusion.NonlinRuns**. You can also write your own utility function using `pymongo` package in the interactive environment. If you have READ/WRITE access, please use them **CAREFULLY**, you may accidentally change the database. 

There are also other functions available to import in `mgk_file_handling.py` to help build your own interfaces. Some of them are:  

  * `upload_linear(db, out_dir, user, confidence, input_heat, keywords, large_files=False, extra=False, verbose=True)`  
    upload out_dir (linear runs) to database. This will NOT perform check or remove existing collections! 
 
  * `upload_nonlin(db, out_dir, user, confidence, input_heat, keywords, large_files=False, extra=False, verbose=True)`  
    upload out_dir (nonlinear runs) to database. This will NOT perform check or remove existing collections!

  * `upload_to_mongo(db, out_dir, user, linear, confidence, input_heat, keywords, large_files = False, extra=False, verbose=True)`  
    upload out_dir to database. This will check if out_dir already exists in current database as `Meta.run_collection_name` before upload.  

  * `get_suffixes(out_dir)`  
     Get all suffixes from specified out_dir.  

  * `isUploaded(out_dir,runs_coll)`  
     Check if the collection `runs_coll` already contains info extracted from `out_dir`. 

  * `remove_from_mongo(out_dir, db, runs_coll)`  
     Remove info relate to `out_dir` from the collection `runs_coll` in `db`.  

  * `clear_ex_lin(db)`  
     User with READ/WRITE access or above can use it to clear documents in the **ex.Lin** collection.  

  * `clear_ex_Nonlin(db)`  
     User with READ/WRITE access or above can use it to clear documents in the **ex.NonLin** collection.  

  * `clear_ex(db)`  
     User with READ/WRITE access or above can use it to clear documents in both **ex.Lin** and **ex.Nonlin** collections.
----
# Execute scripts

If the user prefer using scripts, the following lines should be included at top.
```
import os
import pymongo
import gridfs
from bson.objectid import ObjectId
from mgk_py_interface import *
#login with manual specification
#login = mgk_login(server='mongodb03.nersc.gov',  # if not on cori, use localhost after port forwarding
#                  port='27017',                  # if not on cori, use the port number you forwarded
#                  dbname='mgk_fusion',
#                  user='username',   # relace with actual username
#                  pwd = 'password')  # replace with actual pass

##  or login with the saved .pkl credential with the following two lines.
login = mgk_login()
login.from_saved(os.path.abspath('path/to/credential.pkl'))
#
mgk_fusion = login.connect()
```


----
# An example
A template function 
`get_demo_derived_data(db, collection, query={}, projection={'Meta':1, 'gyrokinetics':1, 'Diagnostics':1})`    
is included for retrieving relevant data by query and use the data to obtain some further derived data of interest.
This function will return a pandas dataframe object ([pandas](https://pandas.pydata.org/pandas-docs/stable/getting_started/install.html#:~:text=Installing%20using%20your%20Linux%20distribution%E2%80%99s%20package%20manager.%20%C2%B6,zypper%20in%20python3-pandas%20%202%20more%20rows%20) module needed to be installed first)
with columns `location, suffix, E_par, omega_drift/omega, kz_vthe/omega,                                  omegastar/omega,ky, gamma, omega, sign of omega, chie/chitot, chii/chitot, chiz/chitot,                                   De/chitot, Di/chitot, Dz/chitot, QEMe/Qtot`  
Users can take it as an example for writing their own function calculating other data of interest for downstream applications.