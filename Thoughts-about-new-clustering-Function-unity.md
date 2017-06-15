I am trying to make the treatment of clustering methods more uniform in the package so it is easier to add more options for clustering techniques. 

The difficulty is that the two different levels of clustering are different with respect to what input they expect when they then call the clustering routines. ClusterD takes dissimilarities (and will convert your X matrix but internally the clustering functions allowed are all dissimilarities). The subsamplingClustering takes n x p X matrices, and doesn’t have the choice of providing a dissimilarity. The reason for this was that clusterD was built with the output of subsampling in mind (i.e. 0-1 dissimilarity matrix); subsamplingClustering requires the clustering function to assign new, unseen data points to the found clusters (if classifyMethod is “All” or “OutOfSample” — the default is “All”) which was done by mediods of the found clusters using the variables in the X matrix. 

So I don’t see how to make a streamlined set of ‘base clustering functions’ that both clusterD and subsampling can call.

**Solution 1**:  the base clustering algorithms are based on dissimilarities, while the user interface can allow an X as well as a disfunction options to convert X into a dissimilarity. 

This is how clusterD got updated to allow input of a X. However, this is problematic, because many base clustering algorithms you might want to build on top of only take X (e.g. spectral clustering, kmeans). And it is more straight-forward to have code that converts from X to an appropriate D than from D to an appropriate X. (IF D can be made into an X with MDS its a possible option for getting X from D, BUT that will really slow everything down if you have to make that conversion every time you subsample, for example, so doesn’t seem like an option). 

And we have the problem of how to assign in the subsample clustering — might have to only do “InSample”, which is not what we are doing now, though I do wonder if it should be the default anyway. “All” was what the tight clustering algorithm does, so that your assignments each time are a mix of the samples in the subsample and out of the subsample, but it does seem problematic, particularly with large datasets, if the proportion subsampled is small. And I feel like ‘InSample’ is what is more commonly done. 

**Solution 2** : the base clustering algorithms all take X. Inverse problems from above. Also, many people want some of the basic clustering (e.g. hierarchical) to take other distances than just euclidean.

**Solution 2a**: Have base clustering functions take what they want, but all the public functions (clusterMany, clusterSingle, clusterD, subsampleClusters) take X and disfunction (with defaults) and manage internally which ones to give to which function internally (and if a chosen clusterFunction takes both, like pam, manual choice of disfunction by user will override using X). This is basically what the clusterMany interface does. This is the most attractive user interface option. However, if clusterD only takes X, then can’t give it 0-1 dissimilarity matrix from subsampling and ensemble methods. And we have a “type” argument to say clustering function expects 0-1. Also some distance functions other than euclidean are

**Solution 3**: Have each clustering function have a tag to identify what it takes, and do severe checking at a million points in the pipeline… So clusterD and subsampleClustering take X and D, while clusterMany, clusterSingle only take X/distFunction combination. There would have to be a way for a user to identify what type of function they had. Maybe make a class for such a clusterFunction, and make a constructor that would create it. This way the class would have a classifier slot as well as a cluster slot and type slot. 





All of these have the issue of if you have to make conversions between X and D, you want to do them at the clusterMany level, not the lower level functions. How that is done is rather awkward right now...