## What is curvature?
The curvature of a surface at a particular point is the rate at which the tangent to that surface changes it's direction with respect to the arc length.

## How to estimate it for point clouds?
Curvature estimation of point clouds involves, representing the point cloud as a Kd-Tree or an OctTree. This is done so that we can efficiently search for nearest neighbours. Now, to find the curvature of the point cloud at a given point, we find its k nearest neighbours (this search is sped up by the KD-tree/ Octree) and then perform an eigen decomposition on these set of values. If the eigen values are e0,e1,e2, the curvature is given by e0/(e0+e1+e2).

Proof of this is led to the reader (and if possible, also update this page with the proof).


