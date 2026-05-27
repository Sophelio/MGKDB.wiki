# Step-by-step instructions to build MGKDB on local machine 
Here we provide detailed instructions to build MGKDB on your local machine such as a laptop


# Installation via pip:
The easiest way to install MGKDB is via pip. No conda environment setup is required.

`pip install MGKDB-fusion`

This installs the following command-line tools:
- `mgk_save_credentials` — save database credentials
- `mgk_upload` — upload simulation data
- `mgk_download` — download simulation data

## Prerequisites

Before using the tools, you will need:

- [MongoDB](https://www.mongodb.com/try/download/community) — the database server
- [mongosh](https://www.mongodb.com/try/download/shell) — the MongoDB shell (Windows: separate install, not bundled with MongoDB)
- [MongoDB Compass](https://www.mongodb.com/products/compass) — optional GUI (bundled with the MongoDB Windows installer)

## Connecting to a database
After installing, save your database credentials by running:
`mgk_save_credentials`

When prompted, enter: `<host>,<port>,<database_name>,<username>,<password>`

For local database setup, refer to the [Local MGKDB Wiki](https://github.com/Sapientai/MGKDB/wiki/Local-MGKDB).

For NERSC database access, refer to the [NERSC Wiki](https://github.com/Sapientai/MGKDB/wiki/MGKDB-at-NERSC).

**Note:** The package is installed as `MGKDB-fusion` but imported in Python as `mgkdb`:

```python
import mgkdb
```

## Manual Setup Instructions:

## Install mongodb 
Download [MongoDB](https://www.mongodb.com/what-is-mongodb) and install it according to the [documentation](https://docs.mongodb.com/manual/administration/install-community/). 
### Instructions on mac using homebrew

`brew tap mongodb/brew`

`brew install mongodb-community@7.0`

`brew --prefix -> /opt/homebrew`

## Build local DB
Start Mongodb

```brew services start mongodb-community@7.0```


### Build database locally 

* mongosh
* show dbs
* use mgk_fusion
* db.createUser( { user: "<db_username>", pwd: "<db_password>",  roles: [ "dbOwner" ] } )
* db.auth("<db_username>", "<db_password>")

## Setting up the environment
A convenient method to access the database tools is using conda environments.
You can find the instructions to build the conda environment in the wiki [here](https://github.com/Sapientai/MGKDB/wiki/Setting-up-the-environment).

## Running python scripts for upload and download : 
### Using the cloned repository
* Clone repo

```git clone git@github.com:Sapientai/MGKDB.git```

* Switch to appropriate branch  (`main` is the stable branch. `develop` is the most up-to-date)

```cd MGKDB/src/mgkdb```

```git checkout <branch_name>```

``` conda activate <conda_env> ```

#### Running for the first time: 
The most convenient method is to save your database credentials to a .pkl file. 
Run the following script to create a credentials file: 
```
python src/mgkdb/support/mgk_save_credentials.py 
```

Step 1: 
`localhost,27017,mgk_fusion,<db_username>,<db_password>`

Step 2: `<credentials_file.pkl>`

From then on, you can use these credentials using -A <credentials_file.pkl>


#### Upload data 
The following command can be used to upload data in a folder to the database 
 
```
python src/mgkdb/mgk_uploader.py -A <credentials_file.pkl> -T <location_test_data>
```

Enter information when prompted

Note : Please exercise caution when uploading to the Database on NERSC 

There is a folder provided in the repo called `test_data` that can be used to test the upload using 
```python src/mgkdb/mgk_uploader.py -A <credentials_file.pkl> -T test_data/TGLF/ -SIM TGLF ```

#### Download data 
You can use the script mgk_download.py to download existing data. The table below gives a few sample commands:

| Description | Command | Comment | 
| -- | -- | --|
| Download a linear run with specific OID | ```python src/mgkdb/mgk_download.py -A <db_credentials.pkl> -C Linear -OID 65e7768e34c451cff4d5b102 -D <local_download_location> ```| - |
|Download specific OID from fs.chunks | ```python src/mgkdb/mgk_download.py -A <db_credentials.pkl> -OID 65e7768d34c451cff4d5b0f2 -D <local_download_location> -S fs_chunks```| `-OID` argument should be from 'files_id' |
| Download specific file from fs.files | ```python src/mgkdb/mgk_download.py -A <db_credentials.pkl> -OID 65e7768d34c451cff4d5b0f2 -D <local_download_location> -F <path_name>/parameters_0001``` | `-F` argument should be from entry 'filename' |

### Using mgkdb as a package : ( Work in progress) 

* Install the mgkdb package as 
```
pip install git+https://github.com/Sapientai/MGKDB.git
```

* Use template files:

We provide the following template files in the repo: `template_download.py` and `template_upload.py`

#### Upload : 
``` python template_upload.py -A <path_to_credentials>.pkl -T <path_to_test_data> -SIM GENE ```

#### Download: 
``` python template_download.py -A <path_to_credentials>.pkl -C linear -OID 672386ed82a5f68b1d9bfb26 -D <download_location> ```

When running these, users will need to provide database credentials interactively or supply credentials saved in a .pkl file with the `-A` argument

Users can create their own python scripts based on these template files.

## View data using MongoDB Compass

* Download and install [MongoDB Compass](https://www.mongodb.com/products/compass)

* Now in the MongoDB Compass application, paste the following connection string (add your database username and password appropriately) in the URL block:
```
mongodb://{db_username}:{db_password}@localhost:27017/?authSource=mgk_fusion&readPreference=primary&directConnection=true&ssl=false
```
* Click connect 
* Once you're logged in, you can click on mgk_fusion on the left side panel to view the database 

## Clear database 

### Delete collections
db.fs.chunks.drop() \
db.fs.files.drop() \
db.LinearRuns.drop() \
db.NonlinearRuns.drop()

### Delete database locally 
db.dropDatabase('mgk_fusion')

