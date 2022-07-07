To initialize the model for your own use, download the zipped file of the repository. On the top of the GitHub repository page, click the green button that says "Code", then choose the last option "Download Zip". This will download the model with all related folders and subfolders.

This model runs using the CUBE travel demand modeling software. Clicking the `ustm_resiliency.cat` Cube catalog file will open Cube and load the application manager for the model. The other folders are as follows:

  - `Base/` Base scenario directory. Child scenarios will be created in this folder. Within this folder and each child scenario, there is an output folder for each model run. For more information on the individual files view [[Outputs Folder]].
  - `CUBE/` Model script and application files
  - `Inputs/` Global inputs directory; contains transit, freight, and other files that do not change between scenarios. For more information on the individual files view [[Inputs Folder]].
  - `params/` Model parameters. For more information on each parameter view [[Parameters]].
  - `Reports/` Calibration and fit report files for Cube. 

Details on running scenarios are given in the [[Creating and Running Scenarios]] page.