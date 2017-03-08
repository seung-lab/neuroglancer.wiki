#Dataset Ingestion
This page describes the general workflow on how to upload datasets  accessible via the [Precomputed API](https://github.com/seung-lab/neuroglancer/wiki/Precomputed-API).

### Naming Conventions
All dataset are stored in a bucket called neuroglance. Dataset names are all lowercase and ends with a version like "zfish_v0". 
To list all datasets currently available run `gsutil ls gs://neuroglancer/` in a terminal or go to `https://console.cloud.google.com/storage/browser/neuroglancer/?project=neuromancer-seung-import` in your browser.

Inside a dataset "directory" you will find layers which can be [directly displayed in neuroglancer](https://github.com/seung-lab/neuroglancer/wiki#how-to-add-a-layer-to-neuroglancer). A layer containing electron microscopy images is named `image`, the labeled image produced by watershed before any agglomeration is called `segmentation` , after agglomeration is named `segmentation_0.2` if it was merged up to a threshold of `0.2`. The output of the convnets is stored in a layer named `affinities`.

## Process
### Copy to build directory
The data we want to ingest is copy to a `build/` subdirectory inside our layer. For example, `gs://neuroglancer/zfish_v0/image/build`. This can be done in our command line by `gsutil -m cp ./path/to/data/* gs://neuroglancer/zfish_v0/image/build/`.<br>
The data should follow the [Chunked representation of volume data.](https://github.com/seung-lab/neuroglancer/wiki/Precomputed-API#chunked-representation-of-volume-data).

### Creating ingestion tasks
Secondly, An "ingestion" task is created for each chunk and pushed to [Google's pull queue](https://console.cloud.google.com/appengine/taskqueues/pull-queue?project=neuromancer-seung-import&serviceId=default).<br>
An example of a task is:
```json
{
   "chunk_path": "gs://neuroglancer/zfish_v0/image/build/0-1024_0-1024_0-128",
   "chunk_encoding": "npz",
   "info_path": "gs://neuroglancer/zfish_v0/image/info"
}
```

It contains the path to chunk to process and the encoding of the chunk require to understand it, the info path contains all the information required to output the files that follows the [Precomputed API](https://github.com/seung-lab/neuroglancer/wiki/Precomputed-API).
We want all tasks to be independent of each other and to only depend on a single chunk.
This means that neuroglancer's chunk size( defined in the info size) should be a multiple of the chunk we are processing, otherwise we would only be able to write a partial chunk requiring some synchronization between tasks. Similarly downsampling is done up to what is possible so that only complete chunks are written.

### Run digestion on a cluster
Thirdly, A cluster is created which runs containers that continuously process tasks until the queue is empty.

### Creating Superdownsample tasks
Imagine the case in which the chunks stored in e `build/` are of size 1024^3 and the chunk size define in info is 64^3. Then there can only be four downsample level which probably won't be enough if the dataset is relatively large.
More downsampling can be done after all the "ingestion" tasks are processed. The scale to be downsample should be defined in the info file.<br> 
For example of a "superdownsampling" task define as:
```json
{
   "chunk_path": "gs://neuroglancer/zfish_v0/image/40_40_45/0-64_0-64_0-64",
   "info_path": "gs://neuroglancer/zfish_v0/image/info"
}
```
Will pull 8 chunks from "gs://neuroglancer/zfish_v0/image/20_20_45/" convering a volume of 128^3 and downsampling it and save it in the chunk_path.

### Creating Mesh tasks
A meshing task can only be apply to a segmentation type layer.
An example of a "mesh" task:
```json
{
   "chunks_key": "gs://neuroglancer/zfish_v0/segmentation/5_5_45/",
   "chunk_dims": "0-1024_0-1024_0-128",
   "info_path":  "gs://neuroglancer/zfish_v0/segmentation/info",
   "lod": 0,
   "simplification":5,
   "segments": []
}
```
* "chunk_key is a path to an scale level, so that you can start meshing from a downsample segmentation for faster processing but where very thin objects might get lost.
* "chunk_dims" specifies the size of the chunks to process, the bigger it is the most memory it will be required.
* "info_path" path to the info file to find which other scales are available.
* "lod": so far neuroglancer supports only one level of detail for meshes.
* "simplification": 0 means no simplification, and 10 is the maximum where most detail is lost.
* "segments": is a list of ids that are presents in the chunk being processed and that we want to produce meshes for, if empty all meshes are produced. 
  
## Kubernets Cluster

First create a kubernets cluster
```
gcloud container --project "neuromancer-seung-import" clusters create "digest-cluster" --zone "us-east1-b" --machine-type "custom-1-6656" --image-type "GCI" --disk-size "100" --scopes "https://www.googleapis.com/auth/compute","https://www.googleapis.com/auth/devstorage.full_control","https://www.googleapis.com/auth/taskqueue","https://www.googleapis.com/auth/logging.write","https://www.googleapis.com/auth/cloud-platform","https://www.googleapis.com/auth/servicecontrol","https://www.googleapis.com/auth/service.management.readonly","https://www.googleapis.com/auth/trace.append" --num-nodes "50" --network "default" --enable-cloud-logging --no-enable-cloud-monitoring
# create a deployment call digest from that image container
gcloud config set container/cluster digest-cluster 
kubectl run digest --image=gcr.io/neuromancer-seung-import/digest 
```
To look at the log of a given 'pods'
```
kubectl get pods
#assuming the id of a pod is digest-1115202986-dw9bc
kubectl logs digest-1115202986-dw9bc
```

Resize cluster to size 30
```
gcloud container clusters resize digest-cluster --size 30 --zone us-central1-a
```
Resize deployment to size 30
```
kubectl scale deployment digest --replicas=30
```
To manually create/update docker image
```
cd neuroglancer/python
# copy your credentials (hopefully a temporally hack)
cp $GOOGLE_APPLICATION_CREDENTIALS ./application_default_credentials.json
#create container
docker build --tag gcr.io/neuromancer-seung-import/digest . 
#push container to google cloud, so that the kubernet cluster can access it
gcloud docker -- push gcr.io/neuromancer-seung-import/digest 
```
