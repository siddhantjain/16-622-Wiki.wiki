| Attribute     | Value      |
| ------------- |:-------------:|
| Paper      | [https://arxiv.org/pdf/1710.07563.pdf](https://arxiv.org/pdf/1710.07563.pdf) |
| Short Summary      | Performs segmentation of a point cloud data by jointly optimizing a 3D convolutional neural network with a CRF. The two are connected by an interpolation layer that interpolates the per-voxel output of the 3D-FCNN to a per-pixel input for the CRF.   |
| Datasets | NYU V2, S3DIS , KITTI, semantic3d.net|

A common practice in the semantic segmentation of 3D points is to combine the output of classifier with a CRF, where the CRF helps to obtain spatially consistent labels. In this paper, for the classifier stage, they use a 3D FCNN. The innovation is to refine the labels generated at the voxel level by the classifier to labels for each point by using Trilinear Interpolation. After this, a fully connected CRF is used to ensure there is spatial consistency between labels that are assigned to each 3D Point. Another innovative point is that both the FCNN and CRF are trained jointly, as they are connected via the trilinear interpolation layer.


Following are some important aspects of the system:

## 3D-FCNN
There is a Fully Convolutional Neural Networks that uses 3D convolutions. In order the make the calculations in the network practical in terms of memory and compute requirements, the data is voxelized. That means groups of points which are under a particular imaginary cube (or side 5cm) are counted as "one super pixel". So, for the space of data points, we will have mostly empty cubes, hence, there is an additional feature added to each voxel (beyond its position, colour and intensity values) which specifies whether the voxel is empty or not. Once voxels, the network architecture can be referred to from the paper, but there is nothing in there that seems very fancy.

## Trilinear Interpolation (TI)
This part is sort of new and interesting. The idea is that the 3D-FCNN gives class label probabilities for each voxel. Now we want to transfer these label probabilities back to each pixel in the voxel. In trilinear interpolation, they assign the probability of a particular label to each pixel as follows:

Find the probability of that particular class in 8 closest voxels to this pixel. Add them up in a weighted manner. The weight of each probability is proportional to how close the voxel is to the current pixel (exact relation can be referred to in the paper at equation 1)

## CRF
In CRF, we try to choose labels for all points, such that the overall energy of the system is low. Given a set of labels for all points, the energy of the system is defined as follows:

Calculate Term 1 (Unary potential): Sum the individual energies for each point, given their label. This energy is proxied by the probability scores, as calculated by the FCNN+TI. 

Calculate Term 2(pairwise potential): Sum the pairwise energies for each pair of points, given their labels. This energy is calculated using something called [Gaussian Kernels](https://arxiv.org/abs/1210.5644). For now, it is enough to understand that the energy depends on the positions of the two points, their RGB values and the probabilities of the labels assigned to them.

Add Term1 and Term2.

## Training
So, after following all aforementioned steps, we have the probabilities for each possible label assignment. The loss function then used is the KL divergence of the probability distribution with ground truth distribution.

In the implementation, some data augmentation (rotation, color augmentation, points sub-sampling) was done to increase dataset size. Also, training was done in two steps. In the first step, only the neural network is optimized to get the first set of unary potentials for the CRF. Eventually, neural network and CRF are trained together with these new weights.








