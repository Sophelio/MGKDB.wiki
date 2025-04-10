# Data format
Data uploaded to MGKDB must be in a specified format. This is done for the following reasons: 
* Ensuring conformity with submodules such as pyrokinetics
* Standardization of the structure for different entries helps easier incorporation into workflows.


The details for the different runs are given below: 

1. GENE: 
GENE runs typically have multiple runs with different suffixes in the same folder. For
The necessary files for GENE runs are 'field', 'nrg', 'omega','parameters'
2. CGYRO: 
The necessary files for GENE runs are 'field', 'nrg', 'omega','parameters'
 ['input.cgyro', "out.cgyro.time","out.cgyro.grids","out.cgyro.equilibrium", "bin.cgyro.geo"]
3. TGLF: 
The necessary files for TGLF runs are `input.tglf, out.tglf.run`   

4. GX: 
The necessary files for GX runs are `gx.in, gx.out.nc`    
5. GS2: 
The necessary files for GS2 runs are `gs2.in, gs2.out.nc`    

Example test data is provided the repository folder [test_data](https://github.com/Sapientai/MGKDB/tree/develop/test_data).
