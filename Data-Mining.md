# clustering

Sometimes a standalone too to undersand data distribution
 to just understand inherent groups cohesive in nature


1. Kmeans - 

1. Hierarchical 
> Agglomerative
>> Linkage - Average, Simple, Complete

> Divisive

Since the group linkages take away individual contributions while forming groups, we may check if individual contributions are still valid towards the cluster- the internal cohesiveness might be lost in the process..
This is done using 

**Silhouette coefficient**
- quick assessment to see if an individual is in the right group 
- value lies between -1 and +1 
= +ve higher values are better 

**R Code**

`sihouette(cluster-matrix,distance-matrix)`


