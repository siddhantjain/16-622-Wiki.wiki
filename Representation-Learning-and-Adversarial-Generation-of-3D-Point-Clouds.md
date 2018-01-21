The key idea of this paper is the introduction of GAN that is trained in the latent space learnt by an auto-encoder(AE) for the point cloud data. The architecture consists of a deep AE network for point clouds that learns to create a latent representation and then trains a plain GAN in that fixed latent representation. It is also argued in the paper that jointly learning the representation and training the GAN could lead to instability in the network.  
### AE-based Representation for Point Clouds
The input to the AE in this paper is a shape (represented as a list of 2048 points) sampled from ShapeNet repository. The lack of natural order in a point cloud poses a challenge for defining convolution operators. In order to overcome this challenge, point coordinates are ordered lexicographically to impose an approximate neighborhood structure on the point set to allow convolutions. By applying the convolution operators on ordered sets, the models obeys permutation invariance of points in the input. 

The encoder architecture consists of convolution layers followed by ReLUs with increasing strides. The last convolution layer is followed by a column-wise maximum to produce 512 dimensional vector which is the basis of latent space. The decoder passes this 512 dimensional variable through 3 connected layers with ReLUs to produce 2048 x 3 output. An approximation to earth mover's distance (EMD)(Appendix A) is used as the loss function for this architecture. 
### Generative Networks for Point Clouds  
In the latent space GAN (lGAN) that is defined in this paper, the raw point cloud input is passed through pre-trained AE that is trained separately for each object class with the EMD loss function. The generator and discriminator operate on the 512 dimensional bottleneck variable of AE and the output of generator is decoded to point cloud with AE. Refer to the figure below.
The authors argue that shallow design for both the generator and discriminator are sufficient to produce realistic results. 
### Evaluation Criteria
The latent representation that is generated using AE is evaluated by applying them as feature extractors on supervised datasets and measuring the performance of linear models that are fitted on top of these features. The AE is trained on all different shape categories from ShapeNet (55 categories with 57000 models) and the 512 dimensional latent space vector is fed to an SVM trained on the de-facto 3D classification benchmark of ModelNet.

For adversarial networks, the GANs are trained on each object category of ShapeNet. Evaluation of GANs is a subjective task which is tackled using inception score (Appendix A). Thus a classification network like PointNet is used to determine effectiveness of GANs in generating synthetic point clouds. Minimum Matching Distance (MMD) and Jenson Shannon Divergence (JSD) (Appendix A) scores indicate that lGAN is less prone to mode collapse.

Through experimentation, the hypothesis that training a GAN in a smaller latent space is more stable is validated. 
### Appendix A
**Earth Mover's Distance**

More commonly known as the _1st order Wasserstein Distance_, EMD measures the distance over two probability distributions over a particular region. Intuitively, this can be viewed as the solution to transportation problem. Let us assume that we have a group of suppliers and consumers with given capacities. The cost of supplier-consumer pair for each capacity is also given. EMD is the solution to finding the optimal transportation strategy such that all consumer orders are satisfied. Further reading on the mathematical intuition is available [here](http://web.stanford.edu/~diamanti/data/2017-latentGANs_ICMLW.pdf).


**Inception Score**

Inception score is used to measure the generator performance and is proven to correlate well with how a human would evaluate the realism of synthetic images. The output is the generator network is passed through an inception model (in the context of point cloud data, PointNet can be used for classifying point data) to get the class probability distribution using which the inception score is computed. The intuition is to use a classifier network to quantitatively determine the effectiveness of GANs in generating synthetic data. Further reading is available [here.](https://arxiv.org/pdf/1708.01729.pdf) 

**Jenson Shannon Divergence**

Similar to  Kullback–Leibler divergence, this is a measure of similarity of two probability distributions. Note that KL divergence is not symmetric and JS divergence is symmetric and smoothened out version of the same.

JSD(P || Q) = 0.5 * D(P || M) + 0.5 * D(Q || M) where M = 0.5 * (P + Q) and D(P || Q) is the KL divergence of P and Q.
### References
It is highly recommended to go through the tutorial on GANs by Ian Goodfellow. It's over 50 pages long but definitely worth the read or alternately watch the recorded tutorial (link posted in the paper) that is over two hours long.

[NIPS 2016 Tutorial: Generative Adversarial Networks](https://arxiv.org/pdf/1701.00160.pdf) 

[Original Paper](http://web.stanford.edu/~diamanti/data/2017-latentGANs_ICMLW.pdf)