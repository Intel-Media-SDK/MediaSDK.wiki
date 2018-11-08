## The documentation below provides information on how to run CI smoke tests locally

**Before running tests ensure that Intel Media SDK located in** `/opt/intel/mediasdk`  

#### Export path to Intel Media SDK folder
```sh
export MFX_HOME=/opt/intel/mediasdk
```
#### Export path to libraries 
```sh
export LD_LIBRARY_PATH=/opt/intel/mediasdk/lib64
```
#### Export path to driver 
```sh
export LIBVA_DRIVERS_PATH=/opt/intel/msdk_driver/lib64
```
#### Clone Infrastructure of Intel Media SDK
```sh
git clone https://github.com/Intel-Media-SDK/infrastructure.git
```

#### Run tests
```sh
python3 ./infrastructure/ted/ted.py

# run hevc-fei smoke tests separately 
python3 ./infrastructure/smoke_test/hevc_fei_smoke_test.py
```