Specimen metadata is provided as a json file.  It can be included as part of bulk neuron candidate upload, or imported directly to the specimen entry in the Specimen table (latter coming soon).

The current format is

```JSON
{
    "brightness": 692.2,                       // Average soma brightness
    "volume": 87578.0,                         // Average soma volume
    "tomography": {                            // Image volume information
        "url": "s3:\\abucket\apath\data.zarr", // A Neuroglancer datasource-compatible reference
        "options": {                           // Neuroglancer-specific settings for the default display of the image data
            "range": [10, 100]
            "window": [0, 120]
        }
    }
}
```

All fields are optional and will only modify the specimen metadata if present.  However, soma brightness and volume values are required to be entered at some point for the metrics filter on Find Candidates to operate as expected.
