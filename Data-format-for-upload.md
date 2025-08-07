# Data format
Data uploaded to MGKDB must be in a specified format. This is done for the following reasons: 
* Ensuring conformity with submodules such as pyrokinetics
* Standardization of the structure for different entries helps easier incorporation into workflows.


The details for the different runs are given below: 

1. GENE: 
GENE runs typically have multiple runs with different suffixes in the same folder.
The necessary files for GENE runs are `field, nrg, omega,parameters`. In addition it needs a geometry file specified in parameters.
For example, for suffix 0001, the filenames should be `field_0001, nrg_0001, omega_0001, parameters_0001`

2. CGYRO: 
Different CGYRO runs are expected to be in contained in separate folders. 
The necessary files for CGYRO runs are `input.cgyro, out.cgyro.time,out.cgyro.grids,out.cgyro.equilibrium, bin.cgyro.geo`

3. TGLF: 
Different TGLF runs are expected to be in contained in separate folders. 
The necessary files for TGLF runs are `input.tglf, out.tglf.run`   

4. GX: 
Different GX runs are expected to be in contained in separate folders. 
The necessary files for GX runs are `gx.in, gx.out.nc`. The file `gx.big.nc` is optional.    

5. GS2: 
Different GS2 runs are expected to be in contained in separate folders. 
The necessary files for GS2 runs are `gs2.in, gs2.out.nc`    

Example test data is provided the repository folder [test_data](https://github.com/Sapientai/MGKDB/tree/develop/test_data).

### Expected folder structure 
The Figure below shows the general structure.
(Note that the filenames include the full path from the parent folder)

![cgyro](https://github.com/user-attachments/assets/e7cd13f9-d6a7-433f-9378-cb7885f67043)
![gene](https://github.com/user-attachments/assets/f54f3a91-c0c0-42e2-90ae-488546c5faa5)
![gs2](https://github.com/user-attachments/assets/c9cd9d2f-d52e-4d0e-a07e-9379a5e8dd75)
![gx](https://github.com/user-attachments/assets/3580a20a-5185-46ae-8139-4ffa0c62b4ad)
![tglf](https://github.com/user-attachments/assets/8305280e-7408-4635-8bbd-e4ca62f8fa19)

### Data curation tools 
We also provide some curation tools to convert data to the required format for MGKDB.
These scripts are intended as templates and should be used with caution.
Users are expected to modify these appropriately to modify their datasets.