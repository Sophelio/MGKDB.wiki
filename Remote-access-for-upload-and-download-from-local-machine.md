# Remote access to MGKDB database at NERSC
When the data to upload is located at NERSC, it is recommended to use the MGKDB command line tools after logging into NERSC for upload. 
In case most of the data is located on a remote machine, users have two options: either create a local MGKDB version, populate it and then merge it to MGKDB at NERSC, or perform the upload remotely (described below).
Here we provide detailed instructions on uploading to and downloading from the MGKDB NERSC database, when on a remote machine

1. ### Setup ssh tunnel
First, we run the following command on the terminal on the local machine (say laptop) to setup ssh tunnel to local port (say 2222)
```ssh -f <nersc_username>@perlmutter-p1.nersc.gov -L 2222:mongodb03.nersc.gov:27017 -N ```
This might prompt you to enter your NERSC credentials with passcode.

Once this tunnel is setup, you do not need to enter your credentials for the next 24 hours.

2. ### Navigate to MGKDB repo
On your local machine, navigate to the MGKDB repository using
``` cd MGKDB ```
(If you are using mgkdb as a package, this step is not necessary)

3. ### Save MGKDB NERSC database credentials to a local file
On your local machine, run the following command and enter your credentials for the NERSC mgkdb database

```
python src/mgkdb/support/mgk_save_credentials.py 
```

At the prompts, enter the following:

prompt 1 : ```localhost,2223,<db_name>,<username>,<password>```

prompt 2: ```<path_to_db_credentials_file.pkl```

4. ### Upload remotely
Using these database credentials saved locally, users can upload data to the NERSC database. Below is a sample command

``` 
python src/mgkdb/mgk_uploader.py  -A <path_to_credientials_file.pkl>  -SIM TGLF -T test_data/TGLF/ 
```
5. ### Download remotely

Similarly, one can also use the database credentials saved locally to download data from the NERSC database 
```
python src/mgkdb/mgk_download.py -A <path_to_db_credentials_file.pkl> -C linear -OID 5f34a53cbafb0f9d07b05741 -D <download_location>
```
