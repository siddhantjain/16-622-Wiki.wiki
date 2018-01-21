| Attribute     | Value      |
| ------------- |:-------------:|
| Paper      | [https://arxiv.org/pdf/1710.07563.pdf](https://arxiv.org/pdf/1710.07563.pdf) |
| Short Summary      | Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.      |
| Datasets | NYU V2, S3DIS , KITTI, semantic3d.net|

A common practice in the semantic segmentation of 3D points is to combine the output of classifier with a CRF, where the CRF helps to obtain spatially consistent labels. In this paper, for the classifier stage they use a 3D FCNN. The innovation is to refine the labels generated at the voxel level by the classifier to labels for each point by using Trilinear Interpolation. After this, a fully connected CRF is used to ensure there is spatial consistency between labels that are assigned to each 3D Point. Another innovative point is that both the FCNN and CRF are trained jointly, as they are connected via the trilinear interpolation layer.





