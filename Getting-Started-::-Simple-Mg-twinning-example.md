In this simple example, we apply the twin-analysis code to the Mg twin boundary dataset in [MTEX documentation](https://mtex-toolbox.github.io/TwinningBoundaries.html).

* Navigate to the folder Examples/Mg-MTEX standard twin dataset
* Run the Grain_reconstruction.m file to reconstruct the EBSD and grain dataset.
* Run the Segmentation_Grains.m
> * This is the main script which has four subscripts: InitialGraph, ClusterGraph, FamilyGraph, and CleanFamilyTree. These scripts respectively construct the graph over the grains, grouping grains together (removes edge from graph over all grains), constructing relationships between grains in a group, and filtering relationships to a consistent hierarchy. 
> * The Inputs.m file is called at the top of this script and stores all of the twin options in the variable "opt". This loads the EBSD and grain data, sets preferences for MTEX, Defines twins and family reconstruction options, defines the geometry based merging parameters, and defines the stress state for Schmid based voting. If the stress-state is not known then you should not use the Schmidt voteWeight to determine parent grains from twins.
> * The GraphEditor is a help script that allows one to modify the ClusterGraph output and the CleanFamilyTree output. The main interaction is through removing or adding edge relationships. The GraphEditor takes a number of options, but the main one is the merged group id (can be plotted as an overlay on grains to visually identify groups of interest). Edge relationships are stored in files (e.g. eRemoveList.txt) which are processed by the ClusterGraph and the CleanFamilyTree functions. If you make edits, you must rerun these graphs for the edits to take place. 
 


