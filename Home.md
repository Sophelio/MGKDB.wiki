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

The database **mgk_fusion** contains mainly two collections: **mgk_fusion.LinearRuns** and **mgk_fusion.NonlinRuns**. 

<!-- For both collections, each document contains five categories as seen in the following tidy tree view. 
![2063885878-tidyTree](https://github.com/Sapientai/MGKDB/assets/1851508/73b7d8a8-d892-4783-b9c9-4627f0ba0cc1) -->

  * **_id**. The unique id for each document.  

  * **Metadata**.  Metadata information. Details are described in the page [Metdata](https://github.com/Sapientai/MGKDB/wiki/Metadata-details)

  * **Files**.  It contains files required to reproduce the simulation run.
 

  * **gyrokineticsIMAS**.  This category follows the [OMAS/IMAS gyrokinetics schema](https://gafusion.github.io/omas/schema/schema_gyrokinetics.html). This dictionary is generated using the [*pyrokinetics*](https://github.com/pyro-kinetics/pyrokinetics) package.

  * **Diagnostics**. This category contains numpy arrays necessary to produce common diagnostic plots. Currently, diagnostics are saved only for GENE simulations and these are listed as below:
        
        1. *Field MoM Snapshots*: Field moment snapshots
        2. *Grid*
        3. *Omega*

**GridFS** saves the binary files larger than 16MB into MGKDB. These files will result in documents in other two collections: **fs.files** and **fs.chunks**. In MGKDB, these files are mainly from the **Files** and **Diagnostics** category.  


# **Interfacing with MGKDB**
You can interface with MGKDB in two different ways : 

* Using python scripts on the command line
* GUI such as MongoDB Compass 


