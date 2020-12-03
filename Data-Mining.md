#  clustering

Sometimes a standalone too to undersand data distribution
 to just understand inherent groups cohesive in nature


## Kmeans - 

## Hierarchical 

### Agglomerative
>> Linkage - Average, Simple, Complete

### Divisive


## Silhouette coefficient

Since the group linkages take away individual contributions while forming groups, we may check if individual contributions are still valid towards the cluster- the internal cohesiveness might be lost in the process..
This is done using Silhouette coeff.

- quick assessment to see if an individual is in the right group 
- value lies between -1 and +1 
= +ve higher values are better 

**R Code**

`sihouette(cluster-matrix,distance-matrix)`


