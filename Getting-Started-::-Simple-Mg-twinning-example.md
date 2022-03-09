In this simple example, we apply the twin-analysis code to the Mg twin boundary dataset in [MTEX documentation](https://mtex-toolbox.github.io/TwinningBoundaries.html).

* Navigate to the folder Examples/Mg-MTEX standard twin dataset
* Run the Grain_reconstruction.m file to reconstruct the EBSD and grain dataset.
* Run the Segmentation_Grains.m
> * This is the main script which has four subscripts: InitialGraph, ClusterGraph, FamilyGraph, and CleanFamilyTree. These scripts respectively construct the graph over the grains, grouping grains together (removes edge from graph over all grains), constructing relationships between grains in a group, and filtering relationships to a consistent hierarchy. 
> * The Inputs.m file is called at the top of this script and stores all of the twin options in the variable "opt". This loads the EBSD and grain data, sets preferences for MTEX, Defines twins and family reconstruction options, defines the geometry based merging parameters, and defines the stress state for Schmid based voting. If the stress-state is not known then you should not use the Schmidt voteWeight to determine parent grains from twins.
> * The GraphEditor is a help script that allows one to modify the ClusterGraph output and the CleanFamilyTree output. The main interaction is through removing or adding edge relationships. The GraphEditor takes a number of options, but the main one is the merged group id (can be plotted as an overlay on grains to visually identify groups of interest). Edge relationships are stored in files (e.g. eRemoveList.txt) which are processed by the ClusterGraph and the CleanFamilyTree functions. If you make edits, you must rerun these graphs for the edits to take place. 
 
Outputs: 

Any node based information can be plotted using MTEX's plot grains functionality. Two examples are given. The first is twin type, which is a map showing which grain fragments are a twin and their type (Highest twin type +1 is an unknown grain, and 0 is for not a twin).
 
![Twin type](https://user-images.githubusercontent.com/7084261/157490440-26f5189b-3759-418a-9f3d-50f704b64836.png)

Second is the generation map which shows whether a twin is first generation, second generation, etc... The -1 is for an untwined grain, 0 is for the parent grain, and 1,2,3, etc... is for the twin generation.

![Twin Generation](https://user-images.githubusercontent.com/7084261/157491168-54fe7e39-06d7-4481-968b-1491ddf4e5db.png)


* Twin area fractions are computed with the getTwinFractions function and are output per twin mode, per mode and generation, and total. This allows complete characterization of twin area contributions.

twinVF = 
        totalArea: 2.0704e+03
          perMode: 0.2381
    perModeAndGen: 0.2381
            total: 0.2381


* We can also look at the statistics of the labeled grains. For instance we can compute the twin thickness based on the K1 plane using the TwinThickness function 

![Twin Fragment Thickness](https://user-images.githubusercontent.com/7084261/157491767-c8bc3c6f-86e8-4d44-b000-86c574a9554b.png)

We can see how many twin fragments are in each cluster 

![Twin Fragments in cluster](https://user-images.githubusercontent.com/7084261/157491855-cc9a0a1d-a7e7-46f1-b959-e8faa2c4dbea.png)

and how many unique twin orientations (Families of grains) are in the clusters 

![Unique twin fragments in cluster](https://user-images.githubusercontent.com/7084261/157492112-34d5d7e1-be43-4c41-8871-e65d465c1f48.png)

Lastly, we can mine the information about Schmid factors to see if for instance if the twin with the highest Schmid factor is present 

![Twin Variant Rank](https://user-images.githubusercontent.com/7084261/157492307-17c305a8-b74e-43f7-a7ef-c29f9a30e90f.png)

