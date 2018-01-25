| Attribute     | Value      |
| ------------- |:-------------:|
| Paper      | (https://arxiv.org/pdf/1711.09869.pdf) |
| Short Summary      | Point cloud is first segmented using an energy minimisation algorithm into Super-Points. A graph is created with the super points as the nodes. Thereafter, this graph is given as an input to a graph convolution system to get the final labels for each point  |
| Datasets | S3DIS, semantic3d.net|


At the time of writing this page, the methodology in this paper has the best results in the semantic3d dataset. The general problem this paper is trying to tackle is that point clouds datasets are generally huge and it's difficult to process all of them using conventional deep learning. So, the approach is to reduce this point cloud representation into what they call as a Super Point Graph. Super-points are sets of points which together form some kind of consistent geometric shape. The problem is similar to clustering of the points, which they solve via a min-cut like energy minimisation problem.

All super points are connected to each other via super-edges, where the super-edges are based on some geometric properties of the super points it connects. Each Super Point in itself is described by a vector of features. These features are essentially the representation of the super-point that (PointNet)[https://github.com/siddhantjain/16-622-Wiki/wiki/PointNet:-Deep-Learning-for-Point-Sets-for-3D-Classification-and-Segmentation] learns. The combination of these embeddings with the edges is fed into a graph convolution method [Expand more on this once there is clarity] which gives the final labels. The graph convolution helps in learning the relationship between different super-points given a set of labels.


