
### DATA 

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

Los Angeles NAIP, for example, will be downloaded here `/DATA/imagery/los_angeles/v1/naip`.



