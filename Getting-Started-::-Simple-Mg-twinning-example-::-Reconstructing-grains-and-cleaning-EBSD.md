The twin-analysis code takes an EBSD dataset named ebsd and corresponding reconstructed grains named grains. For moderate to large datasets, grain reconstruction can be time-consuming and it is best to perform the reconstruction once. MTEX variables can be saved with the .mat extension for later use. 

To start load the twins dataset, specify the reconstruction parameters, and reconstruct grains.
```matlab
%load data
mtexdata twins silent

%set the grain seg angle and the minimum grain size in pixels
seg_angle=5*degree;
min_grain_sz=4;

%Calculate the grains and ebsd grainId
[grains,ebsd.grainId,ebsd.mis2mean] = calcGrains(ebsd('indexed'),'angle',seg_angle);

figure;plot(grains,grains.meanOrientation);
mtexTitle('Uncleaned grains')
figure;plot(ebsd('Magnesium'),ebsd('Magnesium').orientations)
mtexTitle('Uncleaned EBSD')
```
<img src="https://user-images.githubusercontent.com/7084261/99856145-564cfd00-2b56-11eb-8352-0c64c006e91f.png"  width="300"><img src="https://user-images.githubusercontent.com/7084261/99855934-e8a0d100-2b55-11eb-8fe6-cc3d80461ef1.png"  width="300">



Next we might want to remove nan grains or small grains depending on the analysis. We also have a choice of reconstructing the EBSD using fill or another MTEX method. One can easily transfer grain properties to EBSD pixels and it is helpful for both the pixels and grains to be consistent. Over and under cleaning can affect the statistics of the twin microstructure e.g. removing small grains may improve estimate of the number of twins in a cluster, but reduce twin area fraction. Personally, I find TSL OIM grain reconstruction more flexible than MTEX and do most cleaning operations there. 
```matlab
% remove 4 pixel grains and any grains with nan orientations. Fill EBSD to be consistent with grains
ebsd(grains(grains.grainSize<=min_grain_sz)) = [];
ebsd(grains(isnan(grains.meanOrientation))) = [];
ebsd = fill(ebsd('indexed'));
[grains,ebsd.grainId,ebsd.mis2mean] = calcGrains(ebsd('indexed'),'angle',seg_angle);

figure;plot(grains,grains.meanOrientation)
mtexTitle('Cleaned grains')
figure;plot(ebsd('Magnesium'),ebsd('Magnesium').orientations)
mtexTitle('Cleaned EBSD')
```
<img src="https://user-images.githubusercontent.com/7084261/99857382-1fc4b180-2b59-11eb-9672-92c416fa1ddc.png"  width="300"><img src="https://user-images.githubusercontent.com/7084261/99857387-22270b80-2b59-11eb-84a1-67bbb6518989.png"  width="300">

Finally, we want to save for later 
```matlab
%% Save the ebsd and grains for use in segmentation
save('grains_recon.mat','grains')
save('ebsd_recon.mat','ebsd')
```