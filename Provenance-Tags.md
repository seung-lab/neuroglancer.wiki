Imagine working in a chemistry lab without labels on your test tubes or a lab notebook detailing what's in the experiment, crazy right? Unfortunately, as our dataset count increases and our experiments proliferate that seems to be the case for our ultrastructural imaging sets.

Fortunately, we have a new method for dealing with this problem: `provenance` files. Similar to a neuroglancer `info` file which describes the data format and bounding box of all the mip levels of a data layer, a provenance file provides information as to its purpose, who owns it, the manipulations that have been applied to it and by whom. Simply place the provenance file in the same directory as the data layer.

Here's an example `provenance` tag associated with `gs://neuroglancer/pinky40_v11/image`:

```
{
    "sources": [], # if it was e.g. a segmentation it would refer to the source image layer
    "owners": ["tmacrina@princeton.edu", "sseung@princeton.edu", "ws9@princeton.edu", "jingpeng@princeton.edu"],
    "processing": [
        {"method": "ingestion via ChunkFlow.jl", "by": "jingpeng@princeton.edu"}, 
        {"method": "downsample w/ averaging", "by": "ws9@princeton.edu"}
    ], 
    "description": "Channel images of pinky40, aligned by Tommy Macrina (tmacrina@princeton.edu) and Dodam Ih (dih@princeton.edu)"
}
```

From time to time, we'll run a script `neuroglancer/pipeline/scripts/validate_provenance.py` that scans all of our datasets and finds missing provenance files and invalid formats.
