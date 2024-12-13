# Step-by-step instructions to interact with MGKDB at NERSC 
Here we provide detailed instructions to interact with MGKDB at NERSC. 
You will need two sets of access credentials: 
1. NERSC : Access to the NERSC computing infrastructure. NERSC account request can be placed using the instructions given [here](https://docs.nersc.gov/accounts/).
2. MGKDB at NERSC: Access to the MGKDB database at NERSC. Please email michoski@oden.utexas.edu to request access.

## Login to NERSC 
ssh to NERSC using 
```ssh -l <nersc_username> perlmutter.nersc.gov```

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


#### Supplying Credentials
When using these command line scripts, users will need to provide credentials to access the database in one of two ways:  
* Provide a .pkl file with credentials \
or  
* Enter the credentials manually
Here is a sample string : (server location,port,database name,username,password)
`mongodb03.nersc.gov,27017,mgk_fusion,<db_username>,<db_password> `

* If you save the credentials file, you can use it subsequently with the `-A` option 

##### Running for the first time:
The most convenient method is to save your database credentials to a .pkl file. 
Run the following script to create a credentials file: 
```
python src/mgkdb/support/mgk_save_credentials.py 
```
You will be asked for credentials. Enter in the following format

Step 1: 
`mongodb03.nersc.gov,27017,mgk_fusion,<db_username>,<db_password>`

Step 2: `<credentials_file.pkl>`

From then on, you can use these credentials using -A <credentials_file.pkl>

#### Download data 
You can use the script `mgk_download.py` to download existing data.
The table below gives a few sample commands:

| Description | Command | Comment | 
| -- | -- | --|
| Download a linear run with specific OID | ```python src/mgkdb/mgk_download.py -A <db_credentials.pkl> -C linear -OID 5f34a519bafb0f9d07b05721 -D <local_download_location> ```| - |
| Download a non-linear run with specific OID | ```python src/mgkdb/mgk_download.py -A <db_credentials.pkl> -C nonlinear -OID 5ea99df01bbfaec147ee75e3 -D <local_download_location>```| - |
|Download specific OID from fs.chunks | ```python src/mgkdb/mgk_download.py -A <db_credentials.pkl> -OID 5ea99def1bbfaec147ee75a6  -D <local_download_location> -S fs_chunks```| `-OID` argument should be from 'files_id' |
| Download specific file from fs.files | ```python src/mgkdb/mgk_download.py -A <db_credentials.pkl> -OID 5f34a519bafb0f9d07b05721 -F /global/u2/d/dykuang/mgk_test_data/test_local_std/3spec/s_alpha_0002 -D <local_download_location>``` | `-F` argument should be from entry 'filepath' |
| Download from query | ```python src/mgkdb/mgk_download.py -A <db_credentials.pkl>  -C linear -D <local_download_location>  -Q '{"gyrokinetics.wavevector.0.eigenmode.0.growth_rate_norm":0.07023831155981808}'``` | |  

The directory will be created if it does not exist.

#### Upload data 
The following command can be used to upload data in a folder to the database
```
python src/mgkdb/mgk_uploader.py -A <credentials_file.pkl> -T <location_test_data> -SIM <simulation_type>
```

Enter information when prompted

Note : Please exercise caution when uploading to the Database on NERSC 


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

## View data using MongoDB Compass GUI

* On your laptop terminal, forward the ssh tunnel port to a local port :
```
ssh -i ~/.ssh/nersc -f <nersc_username>@perlmutter.nersc.gov -L 2222:mongodb03.nersc.gov:27017 -N 
```
You can use any other port instead of 2222 above. You will be asked to provide login credentials on perlmutter for this.
* Now in the MongoDB Compass application, paste the following connection string (add your database username and password appropriately) in the URL block: 

```
mongodb://<db_username>:<db_password>@localhost:2222/?authSource=mgk_fusion&readPreference=primary&directConnection=true&ssl=false
```

* Click connect
* Once you're logged in, you can click on mgk_fusion on the left side panel to view the database
