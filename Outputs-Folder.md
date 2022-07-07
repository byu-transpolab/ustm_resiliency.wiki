The model has various outputs that can be used for analysis. These are added into 
the `{scenario}/Output` folder within each scenario when it runs. These files are as follows:

  - `01_HIGHWAY_SKIMS.mat` Initial Highway Skims File. This includes travel time and travel distance between TAZ pairs from the base or broken networks.
  - `01_MCLS_COMBINED.mat` Combined Mode Choice Logsums. This is a matrix file for the mode choice logsum between TAZ pairs, for HBW, HBO and NHB.
  - `01_ROWSUMS.DBF` Destination Choice Rowsums. A relative value (meaning it has no absolute value), but it can be compared across scenarios. The difference between the measures of a Base scenario and an alternative Scenario with a damaged link provides an estimate of the accessibility lost when changes due to a damaged highway link for trips originating at zone for trip purpose.
  - `loaded_network.NET` Network Loaded for Congestion. Daily Production-Attraction trips are changed to AM Origin-Destination pairs. These trips are applied to the scenario network to compute congestion on routes from broken link changes.
  - `01_LOADED_HIGHWAY_SKIMS.mat` Loaded Highway Skims File. This includes travel time and travel distance between TAZ pairs with the congested volumes applied.
  - `01_TRAVELTIME_COSTS.DBF` Travel Time Costs. The cost of link closure based solely on travel time changes, by TAZ.