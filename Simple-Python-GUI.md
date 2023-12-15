**Simple Python-based GUI**  
(not tested fully for branch ver 1.4)      
=====
On this page:  

* [Overview](#markdown-header-overview)  

* [Login](#markdown-header-login)  

* [Utility selection](#markdown-header-utility-selection) 

* [Upload](#markdown-header-upload)  

* [Update](#markdown-header-update)

* [View](#markdown-header-view)  

* [Download](#markdown_header-download)  

---

# **Overview**
There is a simple python-based GUI as an interface with the database. The overview is as below:
  
![4189271647-MGKDB (1)](https://github.com/Sapientai/MGKDB/assets/1851508/2448984c-7f73-4a2e-b47b-4af2d8e1502f)

# **Login**

![1348677544-Screenshot from 2020-04-25 11-08-27](https://github.com/Sapientai/MGKDB/assets/1851508/b144d778-362b-40ba-bdad-9be991c81c96)

# **Utility selection**  

![387049250-Screenshot from 2020-04-25 11-08-45](https://github.com/Sapientai/MGKDB/assets/1851508/12ec9587-1d81-4962-8e06-c078c75c48d3)

---

# **Upload** 
 
![3659108809-upload](https://github.com/Sapientai/MGKDB/assets/1851508/e3ecca05-f7d3-4545-8b0b-301fc25839db)
You need to at least fill in three parts:  
 
  * **Target directory**. The folder from which you would like to extract info and upload. The absolute path of it will be stored as `Meta.run_collection_name` in the collection.    
  * **Temp image dir**. A folder to save the temporary image files, contents will be cleaned automatically after upload finishes.  
  * **Linear/Nonlinear**. Though the code will try to find this through searching the parameter file, but it is recommended that you make the selection to confirm. 

If `Use default parameters` are checked, default settings will be used for uploading the target folder. (The result is the same as using command line for uploading. Comments, confidence ... will be auto-filled and time span for diagnostic calculations will be searched from the corresponding nrg file. All legit runs in the leaf will be uploaded including possibly garbage runs and folder name already in the database will be skipped.)
It is recommended that this box NOT checked unless the user is very confident the default settings are appropriate for the data to upload. In this case, following pop up windows will appear for users to enter relevant parameters.

# **Update** 
If the target directory already exists in the database. You will be promoted to the update window.  

![143204501-Screenshot from 2020-04-28 12-50-42](https://github.com/Sapientai/MGKDB/assets/1851508/3122ab16-58c1-4b10-ab95-e9d973455c88)

There are three options for the update:  

* **remove and upload all**. This will remove the existing records and re-upload from the specified target directory.  

* **some files, shared by all runs**. This selection, once made, will only add/update common files shared by all runs to the existing record. For example, if there is a file called *Mynotes* you would like to upload. You will be asked to enter the full name as well as the key you would like this file to appear in the database. In the previous example, you can type *Mynotes* for both fields in the text bar below.  

* **some files, each subject to a certain run**. This selection, once made, will update run-specific files. For example, there are files like *Mynotes_0001, Mynotes_0002, ...* in the folder and you would like to upload some or all of them to the database. You will first type the name *Mynotes* in the textbar requesting filenames. If you only want to upload *Mynotes_0001* and *Mynotes_0002*, you then type `_0001,_0002` in the bottom textbar. If you want to upload ALL of them, you can just type **ALL** (**all** or **All** are also OK) in the bottom bar. 

It is recommended that you leave the checkbox on top checked unless you are pretty certain that files you want to update does not change those info in **Diagnostics** and **gyrokinetics** from the previous upload. 

---
# **View**    
![1552508924-Screenshot from 2020-04-25 11-09-39](https://github.com/Sapientai/MGKDB/assets/1851508/b759aff3-6a76-4f88-9d2a-31ede8b5858d)

First, you need to select which collection to query from the button on top `linear/nonlinear`. 
There are two ways to make plots:  

* **Query with ID**. Simply type those ObjectIds you would like to check out. For example, you can type  

`5ea86d56264ffd568a443879,5ea86d57264ffd568a44388e`   

in the `ObjectId` text bar, select types of diagnostics and then hit `plot`. These ObjectIds are objectId of the documents (i.e. shown in the **_id** field above the **Meta** field), they are **NOT** those ids you see listed under **Diagnostic**.  

* **General Queries**. If this selection is made, the `Filter` bar will be available for taking mongo queries. For example, you can type     
`{"gyrokinetics.code.parameters.kymin": {"$lt": 20}}`    
and click `find` to search in the selected collection for all documents with simulation parameter `kymin` less than 20. If you see correct records returned in the console, you can then make selection of those diagnostics and hit `plot` to compare them.  It should be noticed that the parentheses **cannot** be omitted and double quotes **must** be put around the key fields when the user typed mongo query in the filter bar.
---
# **Download**  

![686460223-Screenshot from 2020-04-28 12-36-55](https://github.com/Sapientai/MGKDB/assets/1851508/25c56fd7-68d0-4944-81c3-58620ad97de7)

There are three different ways for downloading from the database. Again, you will need to select which collection **linear/nonlinear** by using the switch button.  

* **Download with Id**. Download all contents from document that are tagged with specified ObjectId you typed in the `ObjectId` bar.  

* **Download all runs with the same run_collection_name**. As the option says, all saved documents that has the same run_collection_name you specified will all be downloaded. For example, if *run_0001,run_0002,...* are all in the same folder at *path/to/folder/my_runs*, when they are uploaded, each run will result in a mongodb document sharing the same **run_collection_name** as *path/to/folder/my_runs*. When you hit `download`, all the information from these runs will be downloaded.  

* **Download with query**. All the documents returned by your typed mongo query in the `Filter` bar will be downloaded. First check the result by clicking `Find`, if you see records returned from database, then hit `download` button to do the actual download.

As for the downloaded contents, you will see these files in your selected **Download to** folder: 
 
* A summary .json file for contents in the collection.  
* All files that are listed in **Files**.  
* A .pkl file containing a python dictionary. This dictionary consists of numpy arrays that are needed to make diagnostics plots listed in **Diagnostics**.
* Saved diagnostic plot images.