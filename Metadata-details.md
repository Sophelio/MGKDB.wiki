
For each dataset uploaded, there exists metadata that provides information about the run.

Suffixes are defined as runs that share the same metadata. For GENE runs, files corresponding to different suffixes are all in the same parent folder. For all the other code bases, files for each suffix are stored in a separate folder, all contained within a parent folder.

Below we provide more details about the Metadata fields.

## Metadata

Metadata and knowledge tags unique to the run collection. It is divided into four fields, each with sub-fields, as described below:

### DBtag
- **user**: Denotes the user who uploaded and/or ran the simulation.
- **run_collection_name**: The physical location or machine of the GENE output folder that is extracted and uploaded.
- **run_suffix**: The suffix for the simulation run, e.g., `_0001`, `_1`, etc.
- **keywords**: Any Keywords that can tag the uploaded simulation runs. These are obtained by separating the user's inputs with a comma (`,`).
- **comments**: Specific comments for the run, which can aid in searching for specific runs.
- **confidence**:  The user's confidence level for the simulation run based on convergece tests performed, on a scale of 0-3, with rubric given below: ( work in progress). Default value is 0.

| Confidence | Description |
|------------|-------------|
| 3          | Simulation explicitly checked for convergence on at least one variable, add comments with details on which variable |
| 2          | Simulation derived or restarted from more rigorously checked simulation in database |
| 1          | Simulation checked visually for sufficiency, e.g.:<br>• Fluxes appear to saturate near end of simulation<br>• Perturbed structures not piling up at edge of simulated domains<br>• Flux contributions not dominating from wavenumbers at edge of simulated range |
| 0-         | Simulation output was generated |


- **time_uploaded**: The timestamp for the upload.
- **last_updated**: The timestamp for the latest update via the update methods.
- **linked_objectID**: A string that links to the ObjectID of a previously stored run. This is useful for linking reduced model runs, such as TGLF with CGYRO runs. The script checks to ensure that it corresponding ObjectID is present in the database and converts it to ObjectID form before saving.
- **archive_location**: The location where the original data is archived.
- **IsRestart**: Information for runs that have been started from a previous run 
    - **restart**: True or False
    - **Timestep**: Time step of original run that was used to start this run
    - **InitObjectId**: ObjectID of original run

### Scenario_tag
- **Name of actual or hypothetical experiment**: The name of the experiment the code is simulating, e.g., `diiid`, `ITER`, `SPARC`.
- **Scenario_runid**: Run ID.

### Code_tag
- **simulation_type**: The type of simulation code, which must be one of `GENE`, `CGYRO`, `TGLF`, or `GS2`.
- **IsLinear**: Boolean value indicating whether the run is linear or non-linear.
- **quasi_linear**: Boolean value indicating whether the run is quasi-linear.
- **Had1dFluxes**: Boolean value indicating whether 1D fluxes are stored.
- **git hash**: String storing the git hash.
- **platform**: The computing system hosting the simulation.
- **execution date**: Date of execution of the code.
- **workflow type**: The workflow producing the simulation data, e.g., `smarts`, `portals`, etc.

### Publications
- **doi**: The DOI for each publication.


## Sample template file 
For easier uploading of runs, we provide a sample template file [template_user_input.yaml](https://github.com/Sapientai/MGKDB/blob/develop/template_user_input.yaml).