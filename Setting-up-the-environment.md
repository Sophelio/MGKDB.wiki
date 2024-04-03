## Creating the custom conda environment for mgkdb

conda create -n mgkdb python=3.8 \

conda activate mgkdb

Install the packages manually as shown below: 
```
pip install numpy==1.24.3
pip install matplotlib==3.7.4
pip install scipy==1.10.1
pip install h5py==3.9.0
pip install pymongo==3.9.0
pip install bson
```

OR 
Install them together using the `requirements.txt` file as : 
 
`pip install -r requirements.txt` 