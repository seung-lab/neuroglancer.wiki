If you are interested in getting arbitrary 3D multichannel image cutouts from Neuroglancer's Google Storage, follow this guide to get started.

Note that everything is XYZ order except the python server!

Installation
------------

1. git clone this repo in directory referred to here as $NGHOME
2. install virtualenv
3. cd $NGHOME/python
4. virtualenv venv
5. Add `export PYTHONPATH="$NGHOME/python:$PYTHONPATH"` to the bottom of $NGHOME/venv/bin/activate
6. `source venv/bin/activate`
7. pip install -r requirements.txt (make sure pip is updated to most recent version as older versions don't work well with some of the dependencies in requirements.txt)

Now you have neuroglancer and associated libraries installed.
You'll now need to acquire gsutil, the google cloud sdk, and log in to gcloud.

8. https://cloud.google.com/storage/docs/gsutil_install

Once you're done with installing the necessary Google cloud components:

9. The python package you need is in: $NGHOME/python/neuroglancer/ingest/volumes

Reading Images with GCloudVolume
--------------------------------

    from volumes import GCloudVolume

    # Pseudocode:
    # vol = GCloudVolume(dataset_name, layer, mip, cache_files=True)

    # Real Example: Get all of S1 segmentation downsampled once
    vol = GCloudVolume('s1_v0', 'segmentation', 1, cache_files=True)

    # indexes are in terms of mip level, so 1 pixel at mip 1 is 2 pixels at mip 0 for isotropic datasets
    segmentation = vol[x1:x2,y1:y2,z1:z2]

The files will download in `./staging/gcloud/$DATASET/$LAYER/$MIP/`. The second time you access a chunk that's saved on disk, it will use disk rather than the file.

The object returned from `vol[:,:,:]` is an instance of `VolumeCutout`, a subclass of `np.ndarray`. You can do anything you would ordinarily be inclined to do with a numpy array. However, if you'd like to visualize the data associated with this cutout, it comes with a method `save_images` which will write axis aligned (default z-axis) sliced PNGs to disk.

Writing Images with GCloudVolume
--------------------------------

Let's say you are manipulating a dataset and you want to save a sector of processed image to gcloud. You have a 3D or 4D numpy array and know its voxel offset into the volume at the given mip level:

     from volumes import GCloudVolume

     # img is a 3D or 4D (for multichannel) numpy array
     # offset is an x,y,z tuple like (10,2,7)
     img, offset = get_processed_image()

     vol = GCloudVolume('mydataset', layer='segmentation', mip=0)

     vol.upload_image(img, offset)

Coming Soon(?): I'm thinking of making it so that you can write to a volume like `vol[ 0:10, :, : ] = img` followed by a commit process. I'm still trying to work out the right workflow though.

Updating Info Files
-------------------

You can also use GCloudVolume to edit the info metadata files that drive neuroglancer and the ingestion process.

     from volumes import GCloudVolume

     vol = GCloudVolume('mydataset', layer='segmentation', mip=0)

     vol.info['$MYATTR'] = $MYVALUE

     vol.commitInfo() # uploads changes to the cloud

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
