In the resiliency model, the only file that changes with each scenario is the
scenario highway network. These files are additional necessary inputs to the
model that do  not change with each scenario. They are placed within the 
"Inputs" folder, and affect all scenarios. They are as follows:

  - `HH_PROD.dbf` Household productions file. This is extracted from USTM, and
    contains trip productions by purpose. This file is committed to the repository
    and is available on checkout.
  - `LH_Truck.mtx` Freight vehicle origin-destination matrix. Extracted from USTM. 
    This file is committed to the repository and is available on checkout.
  - `OD_rec_DY.mat` Daily recreation OD. Extracted from USTM. This file is committed
     to the repository and is available on checkout.
  - `SE_USTM_BASE2015.dbf` Socioeconomic data for each TAZ. Extracted from USTM.
    This file is committed to the repository and is available on checkout.
  - `transit_skim.mat` Transit travel time skim file. This is created by an offline
    process that averaged transit travel time skims in the WFRC model region
    into a USTM zone system. Travel times that are infeasible are coded as zero.
    This file is committed to the repository and is available on checkout.
  - `USTM_Passenger_XX.MAT` External-external passenger trips. Extracted from USTM. 
    This file is committed to the repository and is available on checkout.

If these files must be changed, care should be taken that changes do not propagate to other scenarios.