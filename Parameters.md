The `params` folder contains model parameters for the choice models. Other model parameters, including value of time and automobile operating cost parameters, are placed directly in the model script code.

## Mode Choice
* Alternative-Specific Constants (`MC_Constants.csv`): These function like intercepts in a linear regression model. The constants control for the observed difference between alternatives resulting from the unobserved utility; if all else is equal, the constants describe what the utility of each mode will be.
   - Transit `K_TRN`
   - Non-Motorized `K_NMOT`

* Generic Coefficients (`MC_Coefficients.csv`): These coefficients have a single estimated parameter. That is, the beta coefficient for these variables has the same value in the utility equation for every alternative. These estimates come from variables that vary naturally across the alternatives.
   - Auto Operating Cost `AUTOCOST`

* Alternative-Specific Coefficients (`MC_Coefficients.csv`): This type of coefficient has a unique estimate for each alternative. This type of estimate comes from variables that are constant across alternatives, like the distance of the trip.
   - Travel Time `CIVTT`    
   - Travel Cost `CCOST`  
   - Walk Time < 1 Mile `CWALK1`  
   - Walk Time > 1 Mile `CWALK2`  

## Destination Choice
* Size Terms (`DESTCHOICE_PARAMETERS.DBF`)
   - Households `HH`
   - Office Employment `OFF_EMP`
   - Other Employment `OTH_EMP`
   - Retail Employment `RET_EMP`

* Impedance Term (`DESTCHOICE_PARAMETERS.DBF`)
   - Mode Choice Logsum `CLSUM`

* Calibration Constants (`DESTCHOICE_PARAMETERS.DBF`): Instead of alternative-specific constants, a destination choice model includes calibration constants based on distance-decay functions.
   - Distance `CDIST`
   - Distance Squared `CDISTSQ`
   - Distance Cubed `CDISTCUB`
