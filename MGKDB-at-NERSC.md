# Step-by-step instructions to interact with MGKDB at NERSC 
Here we provide detailed instructions to interact with MGKDB at NERSC. You will need access credentials for NERSC and the MongoDB.

## Login to NERSC 

% Clone repo
git clone git@github.com:Sapientai/MGKDB.git

cd MGKDB

% Copy test data to upload to local location

cp -r data_linear_multi <location_test_data> 

% Switch to develop branch

git checkout develop_minimal

### Interact directly from the command line 

### Interact with python scripts

### Running python scripts for upload and download : 

When you run the python script for the first time, it will ask for credentials. 
Enter in the following format

Step 1: localhost,27017,mgk_fusion,<db_username>,<db_password>

Step 2: <credentials_file.pkl>

From then on, you can use these credentials using -A <credentials_file.pkl>

#### Download data 
The table below gives a few sample commands to download data 

| Description | Command | Comment | 
| -- | -- | --|
| a | b | c |
| Download a linear run with specific OID | ```python3 mgk_download.py -A <db_credentials.pkl> -C Linear -OID 5f34a519bafb0f9d07b05721 -D <local_download_location> ```| - |
| Download a non-linear run with specific OID | ```python3 mgk_download.py -A <db_credentials.pkl> -C Nonlinear -OID 5ea99df01bbfaec147ee75e3 -D <local_download_location>```| - |
|Download specific OID from fs.chunks | ```python3 mgk_download.py -A <db_credentials.pkl> -OID 65e7768d34c451cff4d5b0f2 -D <local_download_location> -S fs_chunks```| `-OID` argument should be from 'files_id' |
| Download specific file from fs.files | ```python3 mgk_download.py -A <db_credentials.pkl> -OID 65e7768d34c451cff4d5b0f2 -D <local_download_location> -F /Users/venkitesh_work/Documents/work/Sapient_AI/Data/repos/bitbkt_mgkdb/mgk-dev/data_linear_multi/parameters_0001``` | `-F` argument should be from entry 'filename' |
| Download from query | ```python3 mgk_download.py -A <db_credentials.pkl>  -C Linear -D <local_download_location>  -Q '{"gyrokinetics.wavevector.0.eigenmode.0.growth_rate_norm":0.07023831155981808}'``` | |  


#### Upload data 
The following command can be used to upload data in a folder to the database
```python3 mgk_uploader.py -A <credentials_file.pkl> -T <location_test_data>```
Please exercise caution when uploading to the Database on NERSC
Enter information when prompted

## View data using MongoDB Compass GUI

* On your laptop terminal, forward the ssh tunnel port to a local port : ssh -i .ssh/nersc -f <nersc_username>@perlmutter.nersc.gov -L 2222:mongodb03.nersc.gov:27017 -N . You can use any other port instead of 2222 above. You will be asked to provide login credentials on perlmutter for this.
* Now in the MongoDB Compass application, paste the following connection string (add your database username and password appropriately) in the URL block: * mongodb://<db_username>:<db_password>@localhost:2222/?authSource=mgk_fusion&readPreference=primary&directConnection=true&ssl=false
* Click connect
* Once you're logged in, you can click on mgk_fusion on the left side panel to view the database
