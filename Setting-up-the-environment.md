## Creating the custom conda environment for mgkdb
### New way: Using environment.yml

Build the conda environment with the `environment.yml` file [here](https://github.com/Sapientai/MGKDB/blob/develop/conda_env/environment.yml) using: 

```
conda env create -f environment.yml
```
Then install mgkdb as a package inside the environment
```
conda activate mgkdb
##### undo re-install in pip by pyrokinetics
pip uninstall numpy 
conda install numpy 
pip install git+https://github.com/Sapientai/MGKDB.git@develop
```

#### Old way: Using requirements.txt 

conda create -n mgkdb python=3.12

conda activate mgkdb

Install the packages manually as shown below: 
```
pip install numpy==1.24.3
pip install matplotlib==3.7.4
pip install scipy==1.10.1
pip install h5py==3.9.0
pip install pymongo==3.9.0
```

OR 
Install them together using the `requirements.txt` file as : 
 
`pip install -r requirements.txt` 