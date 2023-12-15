You can check out the database locally via GUI tools such as [MongoDB Compass](https://www.mongodb.com/products/compass).    

# Port forwarding to local #
Forward the remote tunnel port to a local port : `ssh -i .ssh/nersc -f YOURACCOUNT@cori.nersc.gov -L 2222:mongodb03.nersc.gov:27017 -N`    
I used 2222 here, but you can use other port specifications. You will be asked to provide login credentials on cori for this. You may save it as a bash script for future use.  

# Connect  
At the start page, connect by pasting the connection string (replace USER and PASS with yours):  
`mongodb://USER:PASS@localhost:2222/?authSource=mgk_fusion&readPreference=primary&appname=MongoDB%20Compass&ssl=false`  
![Screenshot from 2020-04-28 17-29-07.png](https://bitbucket.org/repo/6zjr8KE/images/860136160-Screenshot%20from%202020-04-28%2017-29-07.png)  
If the connection is successful, you can then explore the database by clicking `mgk_fusion` and select the collection listed.  
![Screenshot from 2020-04-28 17-32-31.png](https://bitbucket.org/repo/6zjr8KE/images/1155242996-Screenshot%20from%202020-04-28%2017-32-31.png)  
Be CAREFUL if you have READ/WRITE access to the database. Please double check if the changes are really what you intend to do.  
![Screenshot from 2020-04-25 20-42-52.png](https://bitbucket.org/repo/6zjr8KE/images/2600779293-Screenshot%20from%202020-04-25%2020-42-52.png)