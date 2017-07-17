# The least amount of information...  
Meshes are stored in a binary format described [here](https://github.com/seung-lab/neuroglancer/wiki/Precomputed-API#mesh-representation-of-segmented-object-surfaces)
Meshes are created from our segmentation using this [script](https://github.com/seung-lab/neuroglancer/blob/master/python/neuroglancer/pipeline/tasks.py#L261). Mesh files can be gzipped. 
The frontend decodes these mesh files with this [script](https://github.com/google/neuroglancer/blob/master/src/neuroglancer/mesh/backend.ts#L191), before passing the output to the GPU.  