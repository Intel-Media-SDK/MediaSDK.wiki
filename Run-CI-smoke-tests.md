## The documentation below provides information on how to run CI smoke tests locally

**Before running tests ensure that MediaSDK located in** `/opt/intel/mediasdk`  

#### Export path to mediasdk folder
```sh
export MFX_HOME=${MFX_HOME}:/opt/intel/mediasdk
```
#### Export path to libraries 
```sh
export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:/opt/intel/mediasdk/lib64
```
#### Export path to driver 
```sh
export LIBVA_DRIVERS_PATH=${LIBVA_DRIVERS_PATH}:/opt/intel/msdk_driver/lib64
```

#### Run tests
```sh
python3 ../smoke_test/hevc_fei_smoke_test.py
```