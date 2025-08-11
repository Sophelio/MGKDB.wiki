**MGKDB**
========

On this page:  

* [Introduction](#markdown-header-introduction)  

* [Data Schema](#markdown-header-data-schema)  

* [Interfacing with MGKDB](#markdown-header-interfacing-with-mgkdb)  

---

# **Introduction**
![187836177-MGKDB-pipline](https://github.com/Sapientai/MGKDB/assets/1851508/9ffb4175-4016-4aa3-8b9e-510bfac01723)
 

The MGKDB is a project for developing a database for gyrokinetic simulation data. Currently, MGKDB only supports the code bases GENE, CGYRO, TGLF, GS2 and GX. The current database is physically located at NERSC. You will need two separate credentials (One for accessing NERSC and on for accessing the database) for accessing MGKDB.   

### **What does MGKDB look like?**
MGKDB is structured using **MongoDB**.  MongoDB is a non-relational, sometimes referred to as NoSQL, database structure.  Relational databases, such as the common MySQL database, contains rigidly structure tables to store data.  Non-relational databases, including MongoDB, use a loose format for data collections, based on JSON formatting, meaning that each document (entry) in a collection can hold a unique structure.  MongoDB identifies each document with a unique object ID, given by "_id".  

MGKDB uses **gridfs**, a MongoDB tool for uploading and storing files.  GridFS stores files in chunks, requiring a unique system for storage.  First, the file is broken into chunks.  A file-identifier document is then created in the collection *fs.files*, containing a unique "_id" and a "filepath" that displays the original filepath.  The chunks of the files are stored as documents in the collection *fs.chunks*.  All documents for chunks of one file receive unique "_id" values, but contain the same "files_id" value that calls back to the unique file-identifier "_id" value.  

### **What is MGKDB being developed with?**  
MGKDB is being developed in **Python 3.12** using **PyMongo** packages.  PyMongo is included in Anaconda releases, but if a custom package list was selected, you may need to install PyMongo.  PyMongo is necessary to connect to a MongoDB via Python.  As of yet, no other versions of Python or Anaconda have been tested.  Major packages used in current version includes:
```
numpy==1.24.3
matplotlib==3.7.4
scipy==1.10.1
h5py==3.9.0
pymongo==3.9.0
pyrokinetics
```
We provide an environment.yaml file for build the required conda environment. One can find all the packages listed there.
Any other scripts necessary for running MGKDB are included in this repository.  


### **Naming conventions in MGKDB**  
* In MGKDB linear runs are labeled 'linear' and nonlinear runs are labeled 'nonlin'.
* MGKDB refers to each folder of runs as a 'run collection'.  Upon submitting a folder to MGKDB, each run in the folder will be given a "run_collection_name" value, set as the folder name.  It may be helpful to include 'linear' or 'nonlin' in the folder name.
	* All runs relating to each other should be kept in a single folder with suffixes to identify them, e.g., each run from a linear scan or continuations from checkpoints
	* Runs in the folder are identified by their suffix, e.g. '_0005' or '_rho.95', shown in MGKDB as "run_suffix."  

# **Data Schema**

The database **mgk_fusion** contains mainly two collections: **mgk_fusion.LinearRuns** and **mgk_fusion.NonlinRuns**. For both collections, each document contains five categories as seen in the following tidy tree view. 
![2063885878-tidyTree](https://github.com/Sapientai/MGKDB/assets/1851508/73b7d8a8-d892-4783-b9c9-4627f0ba0cc1)

  * **_id**. The unique id for each document.  

  * **Metadata**.  Metadata information.  

         1. *User*. User who make the upload.  

         2. *run_collection_name*. The physical location of the output folder from which data are extracted for upload.  

         3. *run_suffix*. Suffix for the run, e.g '_0001', '_1', ...  

         4. *keywords*. Any keywords one would like to describe, summary or tag the uploaded folder. These keywords are obtained via separating the users' inputs by comma `,'.  

         5. *confidence*. Confidence level for the simulation on a scale of 0-10. Default value is -1.    

         6. *comments*. Users' comments for this uploaded folder.  

         7. *time_uploaded*. The time stamp for this upload.  

         8. *last_updated*. The time stamp for the latest update via upload methods with shell command, python interactive mode or the simple python GUI.  

  * **Files**.  It contains binary files of two kinds. The value will be 'None' for files not exist in the default.
 
         1. Actual files needed to re-run the simulation.   
               * *autopar*
               * *codemods* 
               * *parameters*  
               * *nrg*  
               * *omega* 
               * *magn_geometry*   
               * *geneerr*  

         2. Other files users would like to share. 

  * **gyrokineticsIMAS**.  This category follows the [OMAS/IMAS gyrokinetics schema](https://gafusion.github.io/omas/schema/schema_gyrokinetics.html). This dictionary is generated by the script used by [GKDB](https://gitlab.com/gkdb/gkdb) project. (GKDB is another currently ongoing project for developing a publicly accessible database of δf flux-tube  gyro-kinetic simulations of tokamak plasmas based on PostgreSQL.)   

  * **Diagnostics**. This category contains numpy arrays necessary to produce common diagnostic plots. Currently, diagnostics listed as below is supported.  
        
        1. *Flux Spectra*: A composed dictionary [spec][quant][direction].  
             * 'spec' gives the species, for example, 'e', 'ion', ...  
             * 'quant' gives the type of flux, for example, 'Qes', 'Ges', 'Pes'(Qes, Ges, Pes as electrostatic heat) 'Qem', 'Gem', 'Pem'(particle and momentum; Qem, Gem, Pem, if the electromagnetic part is also a available). 
             * 'direction' gives either kx or ky space, keys are 'kx' or 'ky'.
  
        2. *Amplitude Spectra*:   Fluctuation amplitude spectra. A composed dictionary of structure [direction][quant]<[species]>.     
              * Key for [direction] is either 'kx' or 'ky'.  
              * [quant] can be ether a field or a moment. In the previous case, key is 'phi'. In the latter case, the species name is appended to "quant".
        
        3. *Shearing Rate*: Available keys are:  
                  * 'my_pos': location of the flux-tube -> not needed  
                  * 'x_local': x-local run -> not needed  
                  * 'y_local': y-local -> not needed  
                  * 'Er_x': radial electric field  
                  * 'abs_phi_fs': absolute of flux-surface averaged potential  
                  * 'omegaExB_x' : ExB shearing rate   
                  * 'phi_zonal_x': ky=0 compenent  
                  * 'vExB_x': ExB velocity  
       
        4. *Time*  The time span used in diagnostic plots.

        5. *field* The last snapshot (wrt to *Time*)  of the corresponding field data.

        6. *mom* The last snapshot (wrt to *Time*) for each particle species.

        7. *Omega* A dictionary containing *ky*, *gamma* and *omega*. 

        4. *Frequency Growth Rate* (DELETED) ***not saving the right things***

        5. *Contours* (DELETED) 'is3d': x-local run -> not needed 
                       'opts': diagnostic option, not needed, except it knows which variable you are plotting
                       'contours': snapshot of data

        6. *Ballamp* (DELETED) 'x_local': x-local run -> not needed
                      'y_local': y-local run -> not needed
                      'only field':  
                      'opts': diag internal options -> not needed
                      'chi_pi': extended parallel coordinate, 
                      'kyval': kymode
                      'ballamps': mode structure


        7. *Cross Phase*  (DELETED)

  * **Plots** Some diagnostics plots that are saved as image binary strings.

**GridFS** saves the binary files larger than 16MB into MGKDB. These files will result in documents in other two collections: **fs.files** and **fs.chunks**. In MGKDB, these files are mainly from the **Files** and **Diagnostics** category.  

There are two more collections **ex.Lin** and **ex.Nonlin**. They contain information for files possibly uploaded unintentionally by the user. For example, if there are both *parameters* and *parameters_0001* (or files like *nrg_0001* and *nrg_0001.h5*) in the same folder of a linear run. Both of them will be uploaded, but the objectid for the file *parameter* (*nrg_0001.h5*) will be stored in **ex.Lin** and the file *parameter_0001* (*nrg_0001*) will be stored in **LinearRuns** under its associated document. The database administrator will clean these two collections on on a regular basis or relocate certain files to **LinearRuns** or **NonlinRuns** upon user's requests.  

# **Interfacing with MGKDB**
You can interface with MGKDB in two different ways : 

* Using python scripts on the command line
* GUI such as MongoDB Compass 


