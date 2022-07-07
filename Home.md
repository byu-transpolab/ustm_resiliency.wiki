Welcome to the ustm_resiliency wiki! This repository contains a CUBE Model to measure the disruptions associated with losing highway links in the Utah Statewide Model Network.

## Table of Contents
- [[Home]] (this page)
- [[Background]]
- [[Setup]]
- [[Inputs Folder]]
- [[Parameters]]
- [[Outputs Folder]]
- [[Creating and Running Scenarios]]

## Model Flow
![Model Layout](https://github.com/byu-transpolab/ustm_resiliency/blob/master/model.jpg)

The model framework (shown above; open image in new tab for a larger image) is designed to capture the utility-based accessibility for a particular origin zone and trip purpose. The model begins with a travel time skim procedure to determine the congested travel time from zone to zone by auto (i.e., ), as well as the shortest network distance (i.e.,) for non-motorized modes using the USTM network. The transit travel time skim is fixed, assuming that transit infrastructure would not be affected by changes to the highway network, thus is held fixed. With the travel time and distance for all modes, the model computes mode choice utility values, destination choice utilities, and corresponding assigned trips. These trips are then used to compute a congested highway network and the related cost of travel time change of the closure.