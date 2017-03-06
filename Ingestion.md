#Dataset Ingestion

First create a kubernets cluster
```
gcloud container clusters create digest-cluster
# create a deployment call digest from that image container
kubectl run digest --image=gcr.io/neuromancer-seung-import/digest 
```


#To manually create/update docker image
```
cd neuroglancer/python
# copy your credentials (hopefully a temporally hack)
cp $GOOGLE_APPLICATION_CREDENTIALS ./application_default_credentials.json
#create container
docker build --tag gcr.io/neuromancer-seung-import/digest . 
#push container to google cloud, so that the kubernet cluster can access it
gcloud docker -- push gcr.io/neuromancer-seung-import/digest 
```
