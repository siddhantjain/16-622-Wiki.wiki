| Attribute     | Value      |
| ------------- |:-------------:|
| Paper      | (https://arxiv.org/pdf/1711.09869.pdf) |
| Short Summary      | Currently reading this paper  |
| Datasets | S3DIS, semantic3d.net|


At the time of writing, the methodology in this paper has the best results in the semantic3d dataset. The general problem this paper is trying to tackle is that point clouds datasets are generally huge and it's difficult to process all of them using conventional deep learning. So, the approach is to reduce this point cloud representation into what they call as a Super Point Graph. Super-points are sets of pixels which together form some kind of consistent geometric shape. The reason I am pointing this out is that just this approach of finding super points might be useful for our project goals as well. Once the dataset size is reduced, PointNet < Add link to pointnet paper summary once it is written > like system is used to get a "Point Cloud Embeddings".  