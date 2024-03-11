# Step-by-step instructions to build local MGKDB on local machine 
Here we provide detailed instructions to build MGKDB on your local machine such as a laptop

## Install mongodb 
Download [MongoDB](https://www.mongodb.com/what-is-mongodb) and install it according to the [documentation](https://docs.mongodb.com/manual/administration/install-community/). 
### Instructions on mac using homebrew
brew tap mongodb/brew

brew install mongodb-community@7.0

brew --prefix -> /opt/homebrew

## Build local DB
% Start Mongoldb

brew services start mongodb-community@7.0

% Clone repo

git clone git@github.com:Sapientai/MGKDB.git

cd MGKDB

% Copy test data to upload to local location

cp -r data_linear_multi <location_test_data> 

% Switch to develop branch

git checkout develop_minimal

### Build database locally 

* mongosh
* show dbs
* use mgk_fusion
* db.createUser( { user: "<db_username>", pwd: "<db_password>",  roles: [ "dbOwner" ] } )
* db.auth("<db_username>", "<db_password>")


### Build collections 

db.createCollection("LinearRuns") \
db.createCollection("NonlinRuns") \
db.createCollection("fs.chunks") \
db.createCollection("fs.files") \
db.createCollection("ex.Lin") \
db.createCollection("ex.Nonlin")

### Running python scripts for upload and download : 

When you run the python script for the first time, it will ask for credentials. 
Enter in the following format

Step 1: localhost,27017,mgk_fusion,<db_username>,<db_password>

Step 2: <credentials_file.pkl>

From then on, you can use these credentials using -A <credentials_file.pkl>

#### Upload data 
% Sample command 
```python3 mgk_uploader.py -A <credentials_file.pkl> -T <location_test_data>```
Enter information when prompted

There is a folder provided in the repo called `data_linear_multi` that can be used to test the upload using 
```python3 mgk_uploader.py -A <credentials_file.pkl> -T <location_test_data>/data_linear_multi ```

#### Download data 
The table below gives a few sample commands to download data 

| Description | Command | Comment | 
| -- | -- | --|
| a | b | c |
| Download a linear run with specific OID | ```python3 mgk_download.py -A <db_credentials.pkl> -C Linear -OID 65e7768e34c451cff4d5b102 -D <local_download_location> ```| - |
|Download specific OID from fs.chunks | ```python3 mgk_download.py -A <db_credentials.pkl> -OID 65e7768d34c451cff4d5b0f2 -D <local_download_location> -S fs_chunks```| `-OID` argument should be from 'files_id' |
| Download specific file from fs.files | ```python3 mgk_download.py -A <db_credentials.pkl> -OID 65e7768d34c451cff4d5b0f2 -D <local_download_location> -F /Users/venkitesh_work/Documents/work/Sapient_AI/Data/repos/bitbkt_mgkdb/mgk-dev/data_linear_multi/parameters_0001``` | `-F` argument should be from entry 'filename' |

## View data using MongoDB Compass

* Download and install [MongoDB Compass](https://www.mongodb.com/products/compass)

* Now in the MongoDB Compass application, paste the following connection string (add your database username and password appropriately) in the URL block:
mongodb://{db_username}:{db_password}@localhost:27017/?authSource=mgk_fusion&readPreference=primary&directConnection=true&ssl=false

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

