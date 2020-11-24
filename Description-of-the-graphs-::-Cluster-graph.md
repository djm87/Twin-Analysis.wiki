The cluster graph is a subgraph of the fragment graph. The ClusterGraph routine begins by constructing a list of edges to keep. These Edges are stored as as a logical array in G_frag.Edges.combineCleaned. The function getEdgeList returns combineCleaned=true for the edges satisfying misorientation relationships, geometric/misorientation conditions, or as specified by the user. Type of edge relationships are also updated in the routine.
```matlab
    %Using the twin Edge list initialized in the G_frag, user defined list, and
    %geometry merging defined a list of edges to keep i.e. G_frag.Edges.combineCleaned
    %In addition we need to make sure the type of relationship i.e. twin,
    %unknown, etc... are appropriately defined
    %======================================================================
    G_frag=getEdgeList(G_frag,opt);
```

Using the combineCleaned array we can remove edges that should not be combined and form G_clust. The remaining edge node pairs in G_clust can then be used with MTEX's merge grain function.
```matlab
    %Remove the edges to compute G_clust and compute the merged grains
    %======================================================================
    G_clust=rmedge(G_frag,G_frag.Edges.pairs(~G_frag.Edges.combineCleaned,1),...
        G_frag.Edges.pairs(~G_frag.Edges.combineCleaned,2));

    [mGrains,parentId] = merge(grains,G_clust.Edges.pairs);  
```

At this point we need to use the parentId from merge to update cluster and fragment graph, update families and types if the cluster stored in the fragment graph has changed. In GetGroupsToCompute the cluster in the family graph are mapped from the old clusters group id to the new group id.
```matlab 
    %Update which cluster has changed compared to the previously computed
    %G_clust that is stored in G_frag and reset properties if needed
    %======================================================================
    %Assign group Ids using mGrains parentId
    G_clust.Edges.Group=parentId(G_clust.Edges.pairs(:,1));
    G_clust.Nodes.Group=parentId;
    G_frag.Nodes.Group=parentId;
    
    %Transfer still valid Family and family vote info to G_clust.. build
    %list of groups that need to be computed
    [G_clust,G_frag] = GetGroupsToCompute(G_clust,G_frag,recompute);
    
    %Update G_frag with groups in G_clust
    G_frag.Nodes.Group(G_clust.Nodes.Id)=G_clust.Nodes.Group;
    G_frag.Edges.Group(:)=0;
    G_frag.Edges.Group(G_frag.Edges.combineCleaned)=G_clust.Edges.Group;
    
    %Update properties for grains that need computing
    %======================================================================
    %Update unknown nodes
    nId_edges=unique(G_clust.Edges.pairs([G_clust.Edges.type~=opt.moriUnknown,G_clust.Edges.type~=opt.moriUnknown]));
    G_clust.Nodes.typeUnknown(:)=true; 
    G_clust.Nodes.typeUnknown(nId_edges)=false;

    % Identify Families in grain clusters 
    [G_clust,G_frag]= AssignFamilyIDs(G_clust,G_frag,grains,mGrains,opt);
    
    % Enforce clusters with single Family to have type = 0
    % This is enforced because types are saved onced the Family has been computed and comes back
    % clean
    [G_clust,G_frag] = SetTypeForUntwinnedCluster(G_clust,G_frag);
    
    % Reset the isNewGroup flag to prevent
    G_clust.Nodes.isNewGroup(:)=false; 
    G_frag.Nodes.isNewGroup(:)=false;
``` 

The end result of the routine can be overlayed on the merged grains.
```matlab
labelNodes=false;labelEdges=false;plotG=true;legendOn=false;
fhandle = plotGraph(grains,mGrains,G_clust,...
    grains.meanOrientation,G_frag.Nodes.Id,...
    labelNodes,labelEdges,legendOn,plotG,[]);
mtexTitle('Graph overlay where edges connect a cluster');hold off 
```

<img src="https://user-images.githubusercontent.com/7084261/100017268-a3c0a880-2da8-11eb-865c-abccb9420853.png"  width="500">

 The main reason we compute the FamilyID for the cluster graph is for the interactive cleaning of the Cluster and later, the FamilyID allows a simple way to map properties from the Family graph to the Cluster graph. We can visualize the FamilyID for the merged grains.
```matlab 
figure;plot(grains,G_clust.Nodes.FamilyID,'noBoundary');hold on;
plot(mGrains.boundary,'lineWidth',2,'lineColor','w');
mtexTitle('Family ID');hold off  
```
<img src="https://user-images.githubusercontent.com/7084261/100018657-cb187500-2daa-11eb-8a7f-57a30fc927e8.png"  width="500">

The cluster which has no twins has a FamilyID of 0 otherwise the FamilyID greater than 0. Evidently some Mg grains have more than one twin variant active.