* [Binary kernels](#binary-kernels)
  - [Field copy kernels](#field-copy-kernels)
  - [Look Ahead kernels](#look-ahead-kernels)
  - [GPU copy and horizontal mirroring kernels](#gpu-copy-and-horizontal-mirroring-kernels)
  - [Weighted Prediction (Fade Detection) kernels](#weighted-prediction-fade-detection-kernels)
  - [Spatial filtering kernels](#spatial-filtering-kernels)
  - [Motion compensation and merge kernels](#motion-compensation-and-merge-kernels)
  - [Motion Estimation kernels (runs on VME)](#motion-estimation-kernels-runs-on-vme)
  - [Resizing kernels](#resizing-kernels)
* [Runtime prerequisites](#runtime-prerequisites)
* [Disable binary kernels at compile time](#disable-binary-kernels-at-compile-time)
* [Build kernels from sources](#build-kernels-from-sources)

# Binary kernels

Media SDK uses few kernels for different purposes. The following sections in detail describe each of them.

## Field copy kernels

These kernels are accessible when Media SDK VPP is configured with mfxExtVPPFieldProcessing.

Kernel sources:
* not published

Pre-built binary kernels:

| Binary kernel | Supported platforms |
| ------------- | ------------------- |
|[genx_fcopy_gen7_5_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/field_copy/isa/genx_fcopy_gen7_5_isa.cpp)|HSW|
|[genx_fcopy_gen8_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/field_copy/isa/genx_fcopy_gen8_isa.cpp)|BDW|
|[genx_fcopy_gen9_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/field_copy/isa/genx_fcopy_gen9_isa.cpp)|SKL, BXT, KBL, CFL, GLK|
|[genx_fcopy_gen10_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/field_copy/isa/genx_fcopy_gen10_isa.cpp)|CNL|
|[genx_fcopy_gen11_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/field_copy/isa/genx_fcopy_gen11_isa.cpp)|ICL|
|[genx_fcopy_gen11lp_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/field_copy/isa/genx_fcopy_gen11lp_isa.cpp)|ICL-LP (Low Power)|

## Look Ahead kernels

These kernels are used if mfxInfoMFX::RateControlMethod is one of:
* MFX_RATECONTROL_LA
* MFX_RATECONTROL_LA_ICQ
* MFX_RATECONTROL_LA_EXT (Gen8+)
* MFX_RATECONTROL_LA_HRD (Gen8+)

Kernel configuration options exposed in mfxExtCodingOption2 MediaSDK uAPI:
* LookAheadDepth
* LookAheadDS
* MaxSliceSize (Gen8)
* MaxSliceSize w/ mfxInfoMFX::LowPower=Disabled (Gen9+)
  - Note: LowPower (VDENC) implementation supports this feature natively

Kernel sources:
* not published

Pre-built binary kernels:

| Binary kernel | Supported platforms |
| ------------- | ------------------- |
|[genx_hsw_simple_me_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/h264_encode/isa/genx_hsw_simple_me_isa.cpp)|HSW|
|[genx_bdw_simple_me_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/h264_encode/isa/genx_bdw_simple_me_isa.cpp)|BDW|
|[genx_skl_simple_me_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/h264_encode/isa/genx_skl_simple_me_isa.cpp)|SKL, BXT, KBL, CFL, GLK|
|[genx_cnl_simple_me_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/h264_encode/isa/genx_cnl_simple_me_isa.cpp)|CNL|
|[genx_icl_simple_me_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/h264_encode/isa/genx_icl_simple_me_isa.cpp)|ICL|
|[genx_icllp_simple_me_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/h264_encode/isa/genx_icllp_simple_me_isa.cpp)|ICL-LP (Low Power)|

## Weighted Prediction (Fade Detection) kernels

These kernels are used via mfxExtCodingOption3::FadeDetection uAPI.

Kernel sources:
* not published

Pre-built binary kernels:

| Binary kernel | Supported platforms |
| ------------- | ------------------- |
|[genx_skl_histogram_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/h264_encode/isa/genx_skl_histogram_isa.cpp)|SKL, BXT, KBL, CFL, GLK|
|[genx_cnl_histogram_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/h264_encode/isa/genx_cnl_histogram_isa.cpp)|CNL|
|[genx_icl_histogram_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/h264_encode/isa/genx_icl_histogram_isa.cpp)|ICL|
|[genx_icllp_histogram_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/h264_encode/isa/genx_icllp_histogram_isa.cpp)|ICL-LP (Low Power)|

## GPU copy and horizontal mirroring kernels

These kernels are used if one of the following conditions are met:
* System memory I/O with mfxInitParam::GPUCopy = MFX_GPUCOPY_ON:
  - For video <> system memory transfers (Gen8+)
  - For BXT, KBL, CFL, GLK (excluding SKL) to support 10-bit color formats (performs copy and shift operation)
  - For Jpeg ARGB support performing RGB < - > BGR conversion (Gen9+)
* Media SDK VPP is configured with mfxExtVPPMirroring::Type = MFX_MIRRORING_HORIZONTAL (Gen8+)

Kernel configuration options exposed in MediaSDK uAPI:
* mfxFrameInfo::Shift (for 10-bit support - for system memory I/O as an option to get data in LSB instead of MSB defined by HW (Gen9+)

Kernel sources:
* not published

Pre-built binary kernels:

| Binary kernel | Supported platforms |
| ------------- | ------------------- |
|[genx_cht_copy_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/copy_kernels/isa/genx_cht_copy_isa.cpp)|BDW|
|[genx_skl_copy_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/copy_kernels/isa/genx_skl_copy_isa.cpp)|SKL, BXT, KBL, CFL, GLK|
|[genx_cnl_copy_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/copy_kernels/isa/genx_cnl_copy_isa.cpp)|CNL|
|[genx_icl_copy_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/copy_kernels/isa/genx_icl_copy_isa.cpp)|ICL|
|[genx_icllp_copy_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/copy_kernels/isa/genx_icllp_copy_isa.cpp)|ICL-LP (Low Power)|

## Motion compensation and merge kernels

These kernels are used if Media SDK VPP is configured with mfxExtVppMctf.

Kernel sources:
* [_studio/mfx_lib/genx/mctf/src/genx_mc.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/mctf/src/genx_mc.cpp)

Pre-built binary kernels:

| Binary kernel | Supported platforms |
| ------------- | ------------------- |
|[genx_mc_gen8_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/mctf/isa/genx_mc_gen8_isa.cpp)|BDW|
|[genx_mc_gen9_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/mctf/isa/genx_mc_gen9_isa.cpp)|SKL, KBL, CFL, BXT, GLK|
|[genx_mc_gen11_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/mctf/isa/genx_mc_gen11_isa.cpp)|ICL|
|[genx_mc_gen11lp_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/mctf/isa/genx_mc_gen11lp_isa.cpp)|ICL-LP (Low Power)|

## Motion Estimation kernels (runs on VME)

These kernels are used if Media SDK VPP is configured with mfxExtVppMctf.

Kernel sources:
* [_studio/mfx_lib/genx/mctf/src/genx_me.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/mctf/src/genx_me.cpp)

Pre-built binary kernels:

| Binary kernel | Supported platforms |
| ------------- | ------------------- |
|[genx_me_gen8_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/mctf/isa/genx_me_gen8_isa.cpp)|BDW|
|[genx_me_gen9_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/mctf/isa/genx_me_gen9_isa.cpp)|SKL, KBL, CFL, BXT, GLK|
|[genx_me_gen11_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/mctf/isa/genx_me_gen11_isa.cpp)|ICL|
|[genx_me_gen11lp_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/mctf/isa/genx_me_gen11lp_isa.cpp)|ICL-LP (Low Power)|

## Spatial filtering kernels

These kernels are used if Media SDK VPP is configured with mfxExtVppMctf.

Kernel sources:
* [_studio/mfx_lib/genx/mctf/src/genx_sd.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/mctf/src/genx_sd.cpp)

Pre-built binary kernels:

| Binary kernel | Supported platforms |
| ------------- | ------------------- |
|[genx_sd_gen8_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/mctf/isa/genx_sd_gen8_isa.cpp)|BDW|
|[genx_sd_gen9_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/mctf/isa/genx_sd_gen9_isa.cpp)|SKL, KBL, CFL, BXT, GLK|
|[genx_sd_gen11_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/mctf/isa/genx_sd_gen11_isa.cpp)|ICL|
|[genx_sd_gen11lp_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/mctf/isa/genx_sd_gen11lp_isa.cpp)|ICL-LP (Low power)|

## Resizing kernels

These kernels perform direct subsampling of any size to 128x64 of luma layer. They are used if one of the following conditions are met:
* Media SDK VPP is configured with mfxExtVPPDeinterlacing::Mode = MFX_DEINTERLACING_ADVANCED_SCD
* Media SDK VPP is configured with mfxExtVppMctf
* Media SDK AVC encoder uses External BRC with SCD (via mfxExtBRC)
* Media SDK AVC encoders use adaptive LTR configured via mfxExtCodingOption3::ExtBrcAdaptiveLTR

Kernel sources:
* [_studio/mfx_lib/genx/asc/src/genx_scd.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/asc/src/genx_scd.cpp)

Pre-built binary kernels:

| Binary kernel | Supported platforms |
| ------------- | ------------------- |
|[genx_scd_gen8_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/asc/isa/genx_scd_gen8_isa.cpp)|BDW|
|[genx_scd_gen9_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/asc/isa/genx_scd_gen9_isa.cpp)|SKL, BXT, KBL, CFL, GLK|
|[genx_scd_gen10_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/asc/isa/genx_scd_gen10_isa.cpp)|CNL|
|[genx_scd_gen11_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/asc/isa/genx_scd_gen11_isa.cpp)|ICL|
|[genx_scd_gen11lp_isa.cpp](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/mfx_lib/genx/asc/isa/genx_scd_gen11lp_isa.cpp)|ICL-LP (Low Power)|

# Runtime prerequisites

Listed binary kernels require cmrt library (igfxcmrt64.so) installed and correctly running on the system to be able to run properly. This library can be build and installed along with https://github.com/intel/media-driver.

# Disable binary kernels at compile time

To disable binary kernels at compile time, configure Media SDK build with the option -DMFX_ENABLE_KERNELS=OFF, i.e.:
```sh
cmake -DMFX_ENABLE_KERNELS=OFF /path/to/mediasdk
```

This will help to significantly reduce Media SDK library footprint on the system.

# Build kernels from sources

To build kernels from sources you need to have Intel Graphics Compiler (IGC) and CM Compiler (CMC) installed:
* https://github.com/intel/cm-compiler
* https://github.com/intel/intel-graphics-compiler

As of now there are issues around proper installation of these packages on the system:
* https://github.com/intel/intel-graphics-compiler/issues/31
* https://github.com/intel/intel-graphics-compiler/issues/33
* https://github.com/intel/intel-graphics-compiler/issues/32
* https://github.com/intel/intel-graphics-compiler/issues/34
* https://github.com/intel/intel-graphics-compiler/issues/35
* https://github.com/intel/intel-graphics-compiler/issues/36
* https://github.com/intel/cm-compiler/issues/3

However, it is possible to rebuild Media SDK kernels if you will manage the following installation for the IGC and CMC:
```sh
.
├── bin
│   ├── cmc
│   └── GenX_IR  # tool from IGC
└── include
    └── cm
        ├── cm_atomic.h
        ├── cm_common.h
        ├── cm_dataport.h
        ├── cm_gateway.h
        ├── cm.h
        ├── cm_internal.h
        ├── cm_linear.h
        ├── cm_printf.h
        ├── cm_sampler.h
        ├── cm_send.h
        ├── cm_svm.h
        ├── cm_target.h
        ├── cmtl.h
        ├── cm_traits.h
        ├── cm_util.h
        ├── cm_vme.h
        ├── gen10_vme.h
        ├── gen11_vme.h
        ├── gen7_5_vme.h
        ├── gen8_vme.h
        └── gen9_vme.h
```

Once the above installation layout is achieved, do the following:
```sh
export CMC_SEARCH_PATH=/path/to/compilers/installation
cmake -DBUILD_KERNELS=ON /path/to/mediasdk
make
make install
```

These commands will permit to rebuild kernels from sources. You may notice that kernels were rebuilt via '''git-diff'''.
