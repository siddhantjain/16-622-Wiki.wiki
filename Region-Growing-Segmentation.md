The core idea is to threshold the difference in curvature and normal values of a point and its neighbours and use that to cluster the points. The way this algorithm works is that, first all points are sorted by their curvature values. After this, the point(s) with the lowest curvature is/are added to a new set, seeds. Low curvature implies, flat surfaces, which are optimal to start segmenting with if we want to reduce the number of segments.

So, for each point in the seeds points, we look at its neighbourhood and add all neighbours whose normal is close (within a threshold) to the seed point are added to the region. Next, we, check the curvature of the neighbour. If this curvature is close to the seed point, we add that the neighbour in the seed point list. This way, we keep adding to the seed point list and choose all neighbours of the seed point which have a normal close to the seed point as a part of the cluster/region. Every point getting added to the seed, is added to the region/cluster as well. All points in the region are removed from the list of points of the cloud.

If the seed point list is empty, a new point (or set of points) is chosen from the total point list whose curvature is now minimum. 

Once all points in the cluster are assigned a label, the method stops.

Reference: (http://pointclouds.org/documentation/tutorials/region_growing_segmentation.php#region-growing-segmentation)