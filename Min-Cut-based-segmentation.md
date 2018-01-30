This is in some sense a direct analogy from 2D image segmentation. What this method achieves is a way to divide the entire point cloud it's given into two point clouds (foreground and background). This method doesn't use curvatures/normals of the point cloud for segmentation because the authors feel that the curvature calculation is tricky in case of outdoor scans as the data is noisy and also in general for complex objects, curvature estimation is tricky. 

## Setup
All the points in the given point cloud are modelled as nodes in the graph. The points are connected to a user-defined number of nearest neighbours. They are all also connected to a source node (foreground) and a sink node (background) which are both virtual and have no corresponding point in the point cloud. The edge weights for the edges connecting points to each other are calculated as function of the distance and a user defined constant. If two points are further away from each other, their weight is lesser and exponentially so. The edge weights for the edges connecting the points to the source are a constant user defined value. The edge weights for the edges connecting the points to the sink is calculated as a ratio of the distance of the point to the object center (given by the user) and the radius (given by the user;an estimate of the span of the object to be segmented). 

## So how do we segment?
Once the graph is set-up, the segmentation algorithm involves removing edges from the graph such that the source node is not connected to the sink node and the sum of the weights of the edges removed is as small as possible. 

Source: http://pointclouds.org/documentation/tutorials/min_cut_segmentation.php#min-cut-segmentation
http://gfx.cs.princeton.edu/pubs/Golovinskiy_2009_MBS/paper_small.pdf