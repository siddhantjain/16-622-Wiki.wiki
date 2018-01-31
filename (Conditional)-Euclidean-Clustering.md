This method is a very straightforward region growing method. The simplest form works as follows:

Take a point in the Point Cloud. Add it to the queue. Now every point in the queue, add all its neighbours which lie within a certain distance threshold to the queue and mark that point as a processed point. Once all the points in the queue are processed, add all those points to a new cluster and clear the queue. Keep doing this process till all the points in the point cloud are processed.

Conditional euclidean clustering is an extension of this algorithm where we can specify a particular condition to add candidates neighbour points. Only if this condition is met are the points added to the cluster. 
