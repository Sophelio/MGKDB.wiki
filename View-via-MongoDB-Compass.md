You can check out the database locally via GUI tools such as [MongoDB Compass](https://www.mongodb.com/products/compass).    

# Port forwarding to local #
Forward the remote tunnel port to a local port : `ssh -I ~/.ssh/nersc -f YOURACCOUNT@saul.nersc.gov -L 2222:mongodb03.nersc.gov:27017 -N`    
I used 2222 here, but you can use other port specifications. You will be asked to provide login credentials on cori for this. You may save it as a bash script for future use.  

# Connect  
At the start page, connect by pasting the connection string (add your database username and password appropriately) in the **URL** block:  
`mongodb://<db_username>:<db_password>@localhost:2222/?authSource=mgk_fusion&readPreference=primary&directConnection=true&ssl=false`
![860136160-Screenshot from 2020-04-28 17-29-07](https://github.com/Sapientai/MGKDB/assets/1851508/562a136d-125d-448a-b90d-302b4c122555)

If the connection is successful, you can then explore the database by clicking `mgk_fusion` and select the collection listed.  
![1155242996-Screenshot from 2020-04-28 17-32-31](https://github.com/Sapientai/MGKDB/assets/1851508/21596628-d81c-4929-b7fc-cbdb0834b834)

Be CAREFUL if you have READ/WRITE access to the database. Please double check if the changes are really what you intend to do.  
![2600779293-Screenshot from 2020-04-25 20-42-52](https://github.com/Sapientai/MGKDB/assets/1851508/dc8903a5-b9dd-4d00-90ea-36af0ecc8ff3)
