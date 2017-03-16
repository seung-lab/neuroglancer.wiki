GCloudVolume
============

If you are interested in getting arbitrary 3D image cutouts from Neuroglancer's Google Storage, follow this guide to get started.

Installation
------------

1. git clone this repo in directory referred to here as $NGHOME
2. install virtualenv
3. cd $NGHOME/python
4. virtualenv venv
5. Add `export PYTHONPATH="$NGHOME/python:$PYTHONPATH"` to the bottom of $NGHOME/venv/bin/activate 
6. `source venv/bin/activate`
7. pip install -r requirements.txt

Now you have neuroglancer and associated libraries installed.
You'll now need to acquire gsutil, the google cloud sdk, and log in to gcloud.

8. https://cloud.google.com/storage/docs/gsutil_install

Once you're done with installing the necessary Google cloud components:

9. The python package you need is in: $NGHOME/python/neuroglancer/ingest/volumes

Using GCloudVolume
------------------

    from volumes import GCloudVolume

    # Pseudocode:
    # vol = GCloudVolume(dataset_name, layer, mip, cache_files=True)

    # Real Example: Get all of S1 segmentation downsampled once
    vol = GCloudVolume('s1_v0', 'segmentation', 1, cache_files=True)

    # indexes are in terms of mip level, so 1 pixel at mip 1 is 2 pixels at mip 0 for isotropic datasets
    segmentation = vol[:,:,:] 

The files will download in `./staging/gcloud/$DATASET/$LAYER/$MIP/`. The second time you access a chunk that's saved on disk, it will use disk rather than the file.

Other Features
--------------

You might also be interested in `$NGHOME/python/neuroglancer/ingest/lib.py` which has many helpful functions like a gcloudFileIterator, though hopefully you won't need to go low level.

You can get lots of helpful information about the volume from:

    vol.info # all about this volume
    vol.layer_type # e.g. 'segmentation', 'image'
    vol.data_type # e.g. 'uint32'

    # for this mip level
    vol.underlying # e.g. (64,64,64)
    vol.shape # size of dataset e.g. (2048, 2048, 256)
    vol.downsample_ratio



