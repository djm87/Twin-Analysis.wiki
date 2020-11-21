In the input file the dataset is loaded, the specimen stress state is defined, twin misorientations and properties are defined, and the properties for constructing the fragment, cluster, family graphs and family tree.

First, datasets can be imported and the crystal symmetry can be extracted by 
```matlab
%% Import datasets
load('ebsd_recon.mat');
load('grains_recon.mat');
 
%% Set crystal symmetry from EBSD
opt.CS=ebsd.CSList';
```

The sample stress state must be specified if schmid based voting or analysis is to be performed.
```matlab
%% Specimen stress state
 opt.sigma=stressTensor([0 0 0; 0 0 0; 0 0 -1])
```

The crystal symmetry can contain multiple phases and an unindexed phase. The misorientation relationship of interest is defined through the mapping function and the crystal symmetry that is relevant is applied at the twin definition. For twins, the k1 plane normal is mapped to the c-axis and and the eta1 shear direction is mapped to the a-axis of the unit cell. The full twin misorientation is then realized by type I or type II twin operation i.e. 180 about k1 or 180 about eta 1. Non-twin misorientations can also be specified and will be considered in another example on Martensitic steels. 
```matlab

```