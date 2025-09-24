# Alvium CSI2 driver for Xilinx Kria KV260 Vision AI Starter Kit

## Overview
This repository contains the manifest files for building the Allied Vision Alvium reference image for the Xilinx Kria KV260 Vision AI Starter Kit.

## Compatibility
This release is tested with:
- Xilinx Kria KV260 Vision AI Starter Kit
- Alvium MIPI CSI-2 cameras with firmware 14

The release is based on the Xilinx Yocto layers 2025.1 and contains the V4L2Viewer 2.4.0.
The CSI2 clock frequency is configured to 750000000 Hz.

This release supports V4L2 and GenICam for CSI2 access.
Vimba X 2025-1 is preinstalled in the Allied Vision camera reference image.

## Quick Start
### Prerequisites
-  Kria KV260 Vision AI Starter Kit
-  Host PC: See Yocto scarthgap system requirments in the [Yocto Project Reference Manual](https://docs.yoctoproject.org/5.0.11/ref-manual/system-requirements.html#system-requirements)
-  Alvium camera with Firmware 14
-  SD Card 8 GB

### Building the reference image

Tip: For the prebake image, skip steps 1-3 and start with step 4.

To install the driver and layer:

1. Install kas
    ```shell
    python3 -m venv .venv
    source .venv/bin/activate
    python3 -m pip install kas
    ```
2.  Accept Vimba X License and Xilinx commercial licenses 
    Vimba X uses a commercial license, which can be found here [Vimba X License](https://cdn.alliedvision.com/fileadmin/content/documents/Terms_Conditions/Terms_and_Conditions_VimbaX_Downloads-EN.pdf). To accept the license please uncomment the following line in the board configuration yaml file:
     ```yaml
    #    LICENSE_FLAGS_ACCEPTED:append = " commercial_vimbax "
    ```
    To build an image using the Xilinx meta layers the commerical xilinx licenses must be accepted. Also some packages in the Xilinx layers depend on facc and faad2, which also are commercially licensed. To accept the licenses uncomment the following line in the board configuration yaml file:
    ```yaml
    #    LICENSE_FLAGS_ACCEPTED:append = " commercial_faac "
    #    LICENSE_FLAGS_ACCEPTED:append = " commercial_faad2 "
    #    LICENSE_FLAGS_ACCEPTED:append = " xilinx "
    ```
3. Build the AVT Image with the command:  
    ```shell
    kas build alvium-kv260-2025.1-avt1.0.0.yml
    ```
4. Flash the image to the SD card.  If you have built the image with yocto, you can find the image here:
            <build_dir>/tmp/deploy/images/k26-smk-kv/av-camera-reference-image-weston-k26-smk-kv.rootfs.wic.zst
5. Boot the board.
6. Check if the camera firmware version is 14 or higher. If the camera has an earlier firmware, perform an update with Vimba X Firmware Updater.

### SDK Installation

Tip: For the prebake image, skip step 1 and start with step 2.

1. Build the SDK installer with the command:
    ```shell
    kas build alvium-kv260-2025.1-avt1.0.0.yml -c populate_sdk
    ```
2. Install the SDK on your system by running the installer script. If you have built the sdk, you can find it here:
   <build_dir>/tmp/deploy/sdk/poky-glibc-x86_64-av-camera-reference-image-weston-cortexa72-cortexa53-k26-smk-kv-toolchain-5.0.12.sh
3. If you have installed the sdk to the default location. You can setup the build environment by running:
   ```shell
   source <bsp_install_dir>/environment-setup-cortexa72-cortexa53-poky-linux 
   ```

### Board configuration
Before a camera can be used a bitstream must be loaded into the FPGA part of the ZynqMP. 
The bitstream must be loaded as root.
This is done using the following commands:
```shell 
    su
    avt-load-bitstream <bitstream name>
```
The following bitstreams are available:
- raw8: This bitstream is needed for GenICam for CSI2 streaming. The camera streams in Mono or Bayer format using v4l2.  
- yuv: The camera can stream with YUV422.
- rgb: The camera can stream with RGB24.

## Limitations
### General
- Only one fixed format per bitstream is support
- Only the port IAS1 on the Allied Vision Adapter Board works

### Video4Linux2 compliance
Set following v4l2-compliance test are expected to fail:
- VIDIOC_QUERY_EXT_CTRL/QUERYMENU
- VIDIOC_G/S_CTRL
- VIDIOC_QUERYCTRL
- VIDIOC_G/S_CTRL
- VIDIOC_(UN)SUBSCRIBE_EVENT/DQEVENT
- VIDIOC_G_FMT
- VIDIOC_TRY_FMT
- VIDIOC_S_FMT
- VIDIOC_REQBUFS/CREATE_BUFS/QUERYBUF

### Allied Vision V4L2Viewer
- The V4L2Viewer does not support all formats that the hardware supports.


## Getting started
### Video4Linux2

cat  /sys/bus/i2c/devices/1-003c/device_temperature

e.g. for Alvium 1500 C-500c on Port IAS1 of kv260:

```shell
avt-load-bitstream yuv
v4l2-ctl -d /dev/v4l-subdev2 --set-ctrl exposure=20000000,gain=100,brightness=0 --set-subdev-selection top=0,left=0,width=1920,height=1080
gst-launch-1.0 v4l2src device=/dev/video0 ! video/x-raw,width=1920,height=1080,framerate=30/1,io-mode=dmabuf ! waylandsink sync=false -v
```

### Vimba X
To get get your Alvium CSI-2 camera and Vimba X up and running, read: [Getting Started with GenICam for CSI-2 and Vimba X](https://cdn.alliedvision.com/fileadmin/content/documents/products/software/software/Vimba/appnote/Getting_started_with_GenICam_for_CSI-2_VimbaX.pdf)
                
# Beta Disclaimer

Please be aware that all code revisions not explicitly listed in the Github Release section are
considered a **Beta Version**.

For Beta Versions, the following applies in addition to the BSD 3-Clause License:

THE SOFTWARE IS PRELIMINARY AND STILL IN TESTING AND VERIFICATION PHASE AND IS PROVIDED ON AN “AS
IS” AND “AS AVAILABLE” BASIS AND IS BELIEVED TO CONTAIN DEFECTS. THE PRIMARY PURPOSE OF THIS EARLY
ACCESS IS TO OBTAIN FEEDBACK ON PERFORMANCE AND THE IDENTIFICATION OF DEFECTS IN THE SOFTWARE,
HARDWARE AND DOCUMENTATION.
