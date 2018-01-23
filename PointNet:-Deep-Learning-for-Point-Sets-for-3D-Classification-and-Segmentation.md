[Paper](https://arxiv.org/pdf/1612.00593.pdf) and [Code](https://github.com/charlesq34/pointnet) are available here.

PointNet proposes an architecture that consumes raw point cloud data directly without the need for transforming into 3D voxel grids. 
## PointNet Architecture
To deal with unordered input set, the paper proposes the use of a single symmetric function, max pooling. The intuition behind using max pooling is that it can take n input points in any order and returns an output that is invariant to the input order. This can also be viewed as the network learning to summarize an input point cloud by a sparse set of key points (which could roughly correspond to the skeleton of the objects on visualization).
### Side Note on using Deep Learning for Unordered Sets
Some approaches use attention mechanism to consume unordered input data but it could shown that these networks are merely learning to sort the input (which is also useful but not leveraging the underlying geometry in the data). Also, the author argues that sorting the data doesn't lead to stable ordering when there are point perturbations and hence not an effective ordering strategy. 

The network is made up of many repeated modules of a general function (multi-layer perceptron in this case) that transforms n dimensional data to k dimensions. A symmetric composition function (max pooling in this case) is applied on multiple such k dimensional outputs. 

The output from the above section forms a k dimensional vector that has information on the global shape features. A linear model like an SVM can be trained on this k dimensional feature vector for classification. However, point segmentation requires global and local knowledge. The author suggests on feeding the global feature vector concatenated with per point features to another network made up of similar structure and outputs n x m scores (say n input points and m classes) to give semantic labelling.

To ensure that the model is invariant to rigid transformations that can be applied to the point cloud data, a mini network (T-net in the paper) is applied directly to the input points. T-net learns the affine transformation matrix of input points and ensures that all the features are aligned correctly.

The architecture of the network will be much clearer in the following image:

Effectively, the network learns a set of optimization functions/criteria that select interesting or informative points of the point cloud and encode the reason for their selection. The final fully connected layers of the network aggregate these learnt optimal values into the global descriptor for the entire shape as mentioned above (shape classification) or are used to predict per point labels (shape segmentation)

Segmentation results compared on ShapeNet dataset with 3DCNN methods show better results for PointNet
## Related Work
The authors summarized some approaches that are being applied for processing point cloud data which are worth looking at.
1) 3D CNNs on Voxalized Shapes - The drawback of this approach could be that the volumetric representation is constrained by its resolution due to data sparsity and also limited by computation costs of 3D convolutions.
2) Multiview CNNs - Render 3D point cloud into 2D images and then apply 2D convnets to classify them.
It could be non trivial to extend this approach for tasks that require inherent 3D structure like shape completion, segmentation etc.
3) Spectral CNNs - Latest works are using these models on meshes. However, they are yet to show efficiency on meshes generated from certain non-isometric shapes such as furniture.
4) Feature based DNNs - Conventional approach that converts 3D data into vector by extracting shape features and then uses a fully connected network to classify that shape.

A more detailed review on these approaches could be found at this [CVPR 2017 talk](http://3ddl.stanford.edu/CVPR17_Tutorial_Overview.pdf) on 3D Deep Learning.
