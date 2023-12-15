On this page:  

* [Upload](#markdown-header-upload) 

* [Upload via files](#markdown-header-upload-via-files) 

* [Update](#markdown-header-data-update)  

* [Donwload](#markdown-header-downloads)

* [Others](#markdown-header-other)  

---


Some easy commands are prepared to run in shell.  

# Upload #

You can upload a folder using a command like:  
`python3 path/to/mgk_uploader.py -T /global/homes/d/dykuang/mgk-dev/data_linear_multi -A path/to/loginpass.pkl`.  
   
If you are running the command for the first time or do not have a credential file yet, you can ignore the -A argument. The code will promote you to create a file.  If the above command is executed on cori, the values for server, port, database name are:  **mongodb03.nersc.gov, 27017, mgk_fusion**. You need to get a username and pass for the database. (Just email me with your preferred name and pass, I will then create one for you).   

If the data is not currently located on cori, the user can first port forward to the machine where the data is located by:  
```
ssh -i .ssh/nersc -f YOURACCOUNT@cori.nersc.gov -L 2222:mongodb03.nersc.gov:27017 -N
```  
and then execute the upload command in the machine where data is located. The values for server, port in this case should be **localhost, 2222** when creating your credential file or if you decide to enter it manually. The port 2222 can be replaced with other available ports allowed on the machine.

Available arguments are:    

  * **-T** or **--target** : the target GENE output folder.  
  * **-A** or **--authenticate**: the path of the saved .pkl authentication file.  
  * **-L** or **--large_files**: whether field,mom or vsp files will be uploaded. Default is FALSE. Set it to True via 'T', 'True', '1', 't' or 'true'.  
  * **-Ex** or **--extra**: whether to upload other user specify extra user specified files. Default is FALSE.  Set it to True via 'T', 'True', '1', 't' or 'true'.      
  * **-K** or **--keywords**: any keywords for description. Word will be separated by comma. Default is 'GENE'. If not specified, user will be asked to enter during the uploading procedure for each leaf directory.  
  * **-X** or **--exclude**: subfolders to exclude from scanning for upload.  
  * **-Img** or **--image_dir**: a folder for saving temporary plot images during the uploading process. The saved images will be automatically cleaned when the uploading process finishes.  
  * **-D** or **--default**: whether or not to use default parameters for uploading. Default value is False. Set it to True via 'T', 'True', '1', 't' or 'true'.  If True, keywords and confidence will be set to their default value. A comment "Upload with default settings" will be appended to `Meta.comments`. Further more, the time span used for relative diagnostic calculations will be searched from corresponding `nrg` files and folder names same as records whose `Meta.run_collection_name` in the database will be automatically skipped.  
  * **-H** or **--input_heat**: whether this is input_heat.  In MW, is for simulations based on experiments with known input heat. Default is 'None'.  (This spec is not functional in current version.)
  * **-V** or **--verbose**: whether to output the summary dictionary to terminal while uploading. Default is False.  

The uploading process will loop over all the leaf directories with root as the target folder. During the uploading process, if certain leaf subdirectory causes exceptions, that folder will be skipped automatically. Common exceptions may include:

  * Certain files not found in the folder.  
  * Calculations provided by subroutines from `Diagnostics` or `gyrokinetics` failed on data in the folder.  


You can use command like:  

`python3 path/to/mgk_clear_ex -A path/to/loginpass.pkl -C collection_type`  

to clear existing documents in **ex.Lin** or **ex.Nonlin** collections.  

* If collection_type is in ['l', 'L', 'linear', 'Linear', 'lin', 'Lin'], **ex.Lin** will be emptied.  
* If collection_type is in ['n', 'N', 'nonlinear', 'Nonlinear', 'non', 'Non'], **ex.Nonlin** will be emptied.  
* If collection_type is in ['b', 'B', 'both', 'Both'], both collections will be emptied.  
---  

## Upload via files
There are also scripts to upload via the pipeline: gene_ouput_folders --> extracted .pkl files --> data base. 
For the first step, one can use the command:  
` python path/to/mgk_folder2file.py -T path/to/target/folder -Img folder/to/save/temporary/images -S folder/to/save/files`  
to extract data from processible runs to specified folder as .pkl file. Each leaf directory will result in a separate file with the time stamp as filename.
Full available arguments are:  
  * **-T** or **--target** : same as above.      
  * **-X** or **--exclude**: same as above.   
  * **-S** or **--save**: path of a folder to save the extracted .pkl files.  
  * **-D** or **--default**: same as above.  
  * **-Img** or **--image_dir**: same as above.  

For the second step, one can use the command:  
`mgk_file2db.py -T path/to/folder -A path/to/credentials/files`  
or  
`mgk_file2db.py -F path/to/file/ -A path/to/credentials/files`  

In the former case, `-T` specifies the folder containing extracted .pkl files uses want to upload to database.
In the latter case, `-F` specifies the path to a file that is containing paths to each .pkl files in the currrent machine to upload.

---
## Update 
If the target directory already exists in the database. You will be promoted to the update options. You can make the selections by typing the index for that option provided on your terminal. In other words, if you just want to update some information, you can just run the upload command above. 

There are several levels querying your inputs. Important ones are as below.  

* Reupload or just update  
![Screenshot from 2020-04-28 17-09-08.png](https://bitbucket.org/repo/6zjr8KE/images/1577772687-Screenshot%20from%202020-04-28%2017-09-08.png)  
    * If you type '0', it will remove the existing records and re-upload from the specified target directory.  
    * If you type '1', you will be promoted to the next level for update.     

* Update options.   
![Screenshot from 2020-04-28 17-09-25.png](https://bitbucket.org/repo/6zjr8KE/images/606568556-Screenshot%20from%202020-04-28%2017-09-25.png)  
    * If you type '0'. This means it will only add/update common files shared by all runs to the existing record. For example, if there is a file called *Mynotes* in the target folder you would like to upload. You will be asked to enter the full name as well as the key you would like this file to appear in the database. In the previous example, you can type *Mynotes* for both once asked. It is recommended that you do not use spaces in the filename and do not use dot when asked to entering the key.  
    * If you type '1'. This means it will update run-specific files. For example, there are files like *Mynotes_0001, Mynotes_0002, ...* in the folder and you would like to upload some or all of them to the database. You will first type the name *Mynotes* in the when asked to type filenames. After hitting `enter`, it will ask you to specify which run to update. If you only want to upload *Mynotes_0001* and *Mynotes_0002*, you then type `_0001,_0002` when asked. If you want to upload ALL of them, you can just hit `Enter`.  

*  You will also see this question at last  
![Screenshot from 2020-04-28 17-10-01.png](https://bitbucket.org/repo/6zjr8KE/images/1639652064-Screenshot%20from%202020-04-28%2017-10-01.png)   
It is recommended you type 'Y', unless unless you are pretty certain that files you want to update does not change those info in **Diagnostics** and **gyrokinetics** from the previous upload. 
---

# Download #
* Save the file with tag ObjectId(5e150c312038695f1da2e956) to *directory/newname*  
`python3 mgk-dev/mgk_download.py -A My_mgk_login.pkl -OID 5e150c312038695f1da2e956 -D directory -S newname`  
* Save the file with tag *filepath* to *directory*:  
`python3 mgk-dev/mgk_download.py -A My_mgk_login.pkl -F filepath -D directory`    
* Save all files in the *collection* with the same *run_collection_name* to *directory* :  
`python3 mgk-dev/mgk_download.py -A My_mgk_login.pkl  -C collection -T run_collection_name -D directory`    
* Save all files related to the particular run of ObjectId(5e150c312038695f1da2ea10) in *collection* to *directory*:  
`python3 mgk-dev/mgk_download.py -A My_mgk_login.pkl  -C collection -OID 5e150c312038695f1da2ea10 -D directory`  

New directory will be created if it does not exist.  
---

# Others #

In scenarios when users want to check if there are any subdirectories/runs inside a target_folder have been previously uploaded or not, one can run  

`python path/to/get_not_uploaded.py -T target_folder -A path/to/credential -L T -F path/to/file/to/save`  
  This command will examine through target_folder and put all its sub directories not currently on database to a file specified by `-F` argument.  

  * **-T** or **-target**: the target folder to inspect.
  * **-A** or **--authenticate**: the path of the saved .pkl authentication file.
  * **-L** or **--linear**: check the `LinearRuns` or `NonlinRuns` collection.  Set it to True via 'T', 'True', '1', 't' or 'true'.  
  * **-F** or **--file**: file path to save the result to.  

In scenarios when users have some list of folders scattered around the system to upload, there is a template bash script shown as below for this uploading task.  

```
#!/bin/bash
DIRS=path/to/file
for f in $(cat $DIRS)
do 
  echo "processing $f"
  python path/to/mgk_uploader.py -T $f -A Mymgk_login.pkl -K cori -D T
done
```

An example of `path/to/file` looks like  `/global/Alpha/example.conf` with following contents.

```
path/to/folder1
path/to/folder2
path/to/folder3
```