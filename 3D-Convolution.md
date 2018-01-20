A short note on what are 3D convolutions in the context of neural networks

From what I looked up, it seems like 3D convolutions were first used to for Human Action Recognition in videos (as described by this [paper](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.169.4046&rep=rep1&type=pdf)). The motivation was that when we were working with videos, we want to also use the temporal information that is present in frames close to our current frame. So, for example, to detect an activity, we want to use the information in the previous frames (if the previous frames seems like person is walking, walking/running seems to be highly likely as opposed to sitting). When we use 2D Convolution, this information is completely lost. Hence, 3D convolutions.

## What are 3D convolutions after all?
Well, they are what one would imagine, instead of multiplying a 2d matrix with 2d patches in an image, we multiply a 3D grid with grids in stacks of images. That's all. An explanation of the different between 1d-2D-3D convolutions can be found on the [stackoveroverflow answer](https://stackoverflow.com/questions/42883547/what-do-you-mean-by-1d-2d-and-3d-convolutions-in-cnn)

3D convolutions based neural networks are super popular in point cloud literature, hence the need to note this for once.