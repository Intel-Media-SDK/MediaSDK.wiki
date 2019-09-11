_This build documentation was tested under clear Ubuntu 18.04 (with gcc-7.4.0) and Ubuntu 19.04 (gcc-8.3.0) but it should work on another OS distributions with various versions of gcc and clang._

## Prepare environment and dependencies
### Install all required common packages:

You can get it in two ways:
* Build from sources:
  * [Intel Media Driver for VAAPI (aka iHD)](https://github.com/intel/media-driver) ([gmmlib](https://github.com/intel/gmmlib) and [LibVA](https://github.com/intel/libva) required)
  * [Intel Media SDK](https://github.com/Intel-Media-SDK/MediaSDK/wiki/Build-Media-SDK-on-Ubuntu)
   
  do not forget to export environment variables:
  ```
  export LIBVA_DRIVERS_PATH=/path/to/iHD_driver
  export LIBVA_DRIVER_NAME=iHD
  export LD_LIBRARY_PATH=/path/to/msdk/lib
  export PKG_CONFIG_PATH=/path/to/msdk/lib/pkgconfig
  ```
* Starting from Ubuntu 19.04 Intel media stack components are available for installation via apt-get (see: [Intel media stack on Ubuntu](https://github.com/Intel-Media-SDK/MediaSDK/wiki/Intel-media-stack-on-Ubuntu)).
  ```
  sudo apt-get install libva-dev libmfx-dev intel-media-va-driver-non-free
  export LIBVA_DRIVER_NAME=iHD
  ```

## Install Gstreamer & plugins

Currently (on 23 Aug 2019) GStreamer package which installs via apt-get does not contain msdk plugin, so we need to build & install this from sources. 

### Build Gstreamer
```
git clone https://gitlab.freedesktop.org/gstreamer/gstreamer
cd gstreamer
./autogen.sh
make
sudo make install
```

### Build gstreamer-plugins-base
```
gstremear plugin base
git clone https://gitlab.freedesktop.org/gstreamer/gst-plugins-base
cd gst-plugins-base
./autogen.sh
make
sudo make install
```

### Build gstreamer-plugins-bad
```
git clone https://gitlab.freedesktop.org/gstreamer/gst-plugins-bad
cd gst-plugins-bad
./autogen.sh
```

After configure log must contains:
```
configure: *** Plug-ins with dependencies that will be built:
	msdk
```
Or you can check why msdk will not be built. Example of error log:
```
configure: *** checking feature: Intel MediaSDK ***
configure: *** for plug-ins: msdk ***
checking for GST_ALLOCATORS... yes
checking for G_UDEV... no
checking for LIBMFX... yes
checking mfx/mfxdefs.h usability... yes
checking mfx/mfxdefs.h presence... yes
checking for mfx/mfxdefs.h... yes
checking for LIBVA_DRM... yes
configure: *** These plugins will not be built: msdk
```

For build & install plugins to you machine:
```
make
sudo make install
```

for check that plugins install:

```
gst-inspect-1.0 | grep msdk
```

output:
```
msdk:  msdkvpp: MSDK Video Postprocessor
msdk:  msdkvp9enc: Intel MSDK VP9 encoder
msdk:  msdkvp9dec: Intel MSDK VP9 decoder
msdk:  msdkvc1dec: Intel MSDK VC1 decoder
msdk:  msdkvp8enc: Intel MSDK VP8 encoder
msdk:  msdkvp8dec: Intel MSDK VP8 decoder
msdk:  msdkmpeg2enc: Intel MSDK MPEG2 encoder
msdk:  msdkmpeg2dec: Intel MSDK MPEG2 decoder
msdk:  msdkmjpegenc: Intel MSDK MJPEG encoder
msdk:  msdkmjpegdec: Intel MSDK MJPEG decoder
msdk:  msdkh265enc: Intel MSDK H265 encoder
msdk:  msdkh265dec: Intel MSDK H265 decoder
msdk:  msdkh264enc: Intel MSDK H264 encoder
msdk:  msdkh264dec: Intel MSDK H264 decoder
```

## Usage examples

GStreamer has built-in debug facilities contolled by --gst-debug-level=* option.

Debug levels:
 * 0 - no logging
 * 7 - maximum level
```
gst-launch-1.0 --gst-debug-no-color --gst-debug-level=7 filesrc location=in.file ! filesink location=out.file
```
### Download stream
```
wget https://fate-suite.libav.org/h264-conformance/AUD_MW_E.264
```

### Decode
H264 video decode and save as a raw file
```
gst-launch-1.0 filesrc location=AUD_MW_E.264 \
   ! h264parse ! msdkh264dec                 \
   ! filesink location=aud_mw_e176x144.yuv
```

### Encode
Encode raw video as H265
```
gst-launch-1.0 filesrc location=aud_mw_e176x144.yuv \
   ! videoparse width=176 height=144                \
   ! msdkh265enc ! filesink location=aud_mw_e176x144.hevc
```
### Transcode 

Transcode h264 to h265

```
gst-launch-1.0 \
    filesrc location=AUD_MW_E.264      \
    ! h264parse ! msdkh264dec          \
    ! videoparse width=176 height=144  \
    ! msdkh265enc ! filesink location=AUD_h264_to_h265.hevc
```

Decode -> VPP -> Encode
```
gst-launch-1.0 \
    filesrc location=AUD_MW_E.264 ! h264parse ! msdkh264dec \                   
    ! msdkvpp ! video/x-raw, width=352, height=288          \
    ! videoparse width=352 height=288 !  msdkh265enc        \
    ! filesink location=h264d_VPPresize_h265e.hevc
```

## Useful links
* [GStreamer Tutorials](https://gstreamer.freedesktop.org/documentation/tutorials/index.html?gi-language=c)

