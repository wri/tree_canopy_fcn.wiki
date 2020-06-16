
### DATA ACQUISITION

Download Lidar/RBGN data using this [script](https://github.com/wri/tree_canopy_fcn/blob/master/scripts/data.py)

Below <AOI_NAME> corresponds to the name of the config file [here](https://github.com/wri/tree_canopy_fcn/tree/master/aois).

```bash
# create train,valid,test tilesets
python data.py tilesets <AOI_NAME>

# get lidar data:
python data.py lidar <AOI_NAME>

# get rbgn data (here using naip instead of default):
python data.py descarteslabs <AOI_NAME> --product naip
```

Taking Los Angeles for example:

* NAIP imagery will be downloaded here `/DATA/imagery/los_angeles/v1/naip`
* LIDAR imagery will be downloader here `/DATA/imagery/los_angeles/v1/lidar`
* a CSV of the RGBN downloads will be downloaded here `/DATA/download-csvs`

---

### STATS/DSETS

Now process the data and create datasets:

1. https://github.com/wri/tree_canopy_fcn/blob/master/cli/dataset.py
2. http://localhost:8080/notebooks/notebooks/ab/GERNERATE_TARGETS-SPOT.ipynb

---

### RUN PREDICTIONS

https://github.com/wri/tree_canopy_fcn/blob/master/scripts/predict.py

---

### UPLOAD TO GCS

```bash
# from pred dir
gsutil -m cp *.tif gs://lidar-lulc/GREENSPACE/predictions/p1/belohorizonte/v1/

echo uri > /home/ericp/tree_canopy_fcn/repo/scripts/belohorizonte-p1-uris.csv
gsutil ls gs://lidar-lulc/GREENSPACE/predictions/p1/belohorizonte/v1/*.tif >> /home/ericp/tree_canopy_fcn/repo/scripts/belohorizonte-p1-uris.csv



# or

date


gsutil -m cp *.tif gs://lidar-lulc/GREENSPACE/predictions/p2-naip/belohorizonte/v1/

date

echo uri > /home/ericp/tree_canopy_fcn/repo/scripts/belohorizonte-p2-naip-uris.csv
gsutil ls gs://lidar-lulc/GREENSPACE/predictions/p2-naip/belohorizonte/v1/*.tif >> /home/ericp/tree_canopy_fcn/repo/scripts/belohorizonte-p2-naip-uris.csv

date



```
---

### UPLOAD TO GEE



