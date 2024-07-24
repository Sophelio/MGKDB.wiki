## Creating the custom conda environment for mgkdb
### New way: Using environment.yml

Build the conda environment with the `environment.yml` file using: 

```
conda env create -f environment.yml
```

Implement the instructions given below (and in the file additions.txt) 
```
conda activate mgkdb

git clone git@github.com:pyro-kinetics/pyrokinetics.git
cd pyrokinetics

pip install . 
```









#### Old way: Using requirements.txt 

conda create -n mgkdb python=3.8 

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