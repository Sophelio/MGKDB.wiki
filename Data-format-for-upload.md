# Data format
Data uploaded to MGKDB must be in a specified format. This is done for the following reasons: 
* Ensuring conformity with submodules such as pyrokinetics
* Standardization of the structure for different entries helps easier incorporation into workflows.


The details for the different runs are given below: 

1. GENE: 
GENE runs typically have multiple runs with different suffixes in the same folder.
The necessary files for GENE runs are `field, nrg, omega,parameters`.
For example, for suffix 0001, the filenames should be `field_0001, nrg_0001, omega_0001, parameters_0001`

2. CGYRO: 
CGYRO runs are expected to have different runs in separate folders. 
The necessary files for CGYRO runs are `input.cgyro, out.cgyro.time,out.cgyro.grids,out.cgyro.equilibrium, bin.cgyro.geo`

3. TGLF: 
TGLF runs are expected to have different runs in separate folders. 
The necessary files for TGLF runs are `input.tglf, out.tglf.run`   

4. GX: 
GX runs are expected to have different runs in separate folders. 

```mermaid
GX_linear 
    A[Gx_linear/run1] --> B[gx.big.nc]
    A --> C[gx.in]
    A --> D[gx.out.nc]

The necessary files for GX runs are `gx.in, gx.out.nc`    
5. GS2: 
GS2 runs are expected to have different runs in separate folders. 
The necessary files for GS2 runs are `gs2.in, gs2.out.nc`    

Example test data is provided the repository folder [test_data](https://github.com/Sapientai/MGKDB/tree/develop/test_data).

We also provide some curation tools to convert 
These scripts are intended as templates and should be used with caution.
Users are expected to modify these appropriately to modify their datasets.