# Tracking Hardware

## Goals
* Inside-out tracking
* Full-body tracking
* Option for AR passthrough
* 3D-printed casing
* VSLAM processing on SBC (single-board computer) on headset
* Option to replace SBC independent of other hardware
* Ability to run tethered (Ethernet video stream w/ reprojection on headset) and untethered

## Brainstorming
* Headset: VSLAM (stereo) + IMU
* Controllers: VSLAM (mono) + IMU + marker tracking (marker on headset)
* Body: IMU
* Processor: separate SBCs for VSLAM and rendering (with tethered option replacing the latter)

## Current plans
* Fusion of IMUs (fast response) and shared VSLAM map (accuracy)
* ESP-Cam modules streaming to a SBC over wireless connection
* Two cameras on headset, one on each controller

## Product links
* [ESP32-Cam](https://www.aliexpress.com/item/33002112079.html?spm=a2g0s.9042311.0.0.44904c4dNOZ3Zs) (wireless camera module)
* [Heat sinks](https://www.aliexpress.com/item/4000156247060.html?spm=a2g0o.productlist.0.0.18a27fddaM3HUm&algo_pvid=d3befa38-048b-4a54-83e2-1ebdb848ea48&algo_expid=d3befa38-048b-4a54-83e2-1ebdb848ea48-5&btsid=3bbcf376-0e3d-4256-9b00-bf93360738be&ws_ab_test=searchweb0_0,searchweb201602_9,searchweb201603_55) (the ESP32-S on the ESP32-Cam gets hot)
* [LSM6DS3](https://www.ebay.com/itm/IIC-SPI-LSM6DS3-3-Axis-Gyroscope-Accelerometer-6-Axis-Sensor-Transfer-Module/222703557064?hash=item33da2a99c8:g:dYQAAOSwEEBZ-2DI) (IMU)
* [5V boost converter](https://www.aliexpress.com/item/33039342249.html?spm=a2g0o.productlist.0.0.4a3f12002nhPxl&algo_pvid=6d731e05-53c1-42ba-bd9a-07990ca55953&algo_expid=6d731e05-53c1-42ba-bd9a-07990ca55953-0&btsid=2b3f6a0a-45b6-4981-ac8a-8786ca29ab70&ws_ab_test=searchweb0_0,searchweb201602_9,searchweb201603_55)
* [MPU-6050](https://www.aliexpress.com/item/2035926647.html?spm=a2g0o.productlist.0.0.67cf6b43uGotAs&algo_pvid=4fc494a2-ff27-4f18-8fc2-5021cc8ae1e2&algo_expid=4fc494a2-ff27-4f18-8fc2-5021cc8ae1e2-5&btsid=49702823-e82e-4e6b-819c-aeaf961ebd58&ws_ab_test=searchweb0_0,searchweb201602_9,searchweb201603_55) (6 DoF IMU)
* [MPU-9255](https://www.ebay.com/itm/1PCS-MPU-9255-Sensor-Module-Three-axis-Gyroscope-Accelerometer-Magnetic-Field/201538109158?epid=930743301&hash=item2eec9b7ee6%3Ag%3AOMgAAOSwZ8ZW4CXZ&LH_BIN=1) (9 DoF IMU)
* [OV2640](https://www.aliexpress.com/item/33031337686.html?spm=a2g0o.productlist.0.0.78c279a7RA5l7P&algo_pvid=7b912c3f-91b4-4fdd-a677-3dbb5a973e37&algo_expid=7b912c3f-91b4-4fdd-a677-3dbb5a973e37-0&btsid=4cfa495b-30a8-4e89-a515-e6db519392a4&ws_ab_test=searchweb0_0,searchweb201602_9,searchweb201603_55) (binocular camera)
* [OV2640 with fisheye lens](https://www.banggood.com/5pcs-Lengthen-Fisheye-Lens-TTGO-Camera-Module-OV2640-2-Megapixel-Adapter-Support-YUV-RGB-JPEG-For-T-Camera-Plus-ESP32-DOWDQ6-8MB-SPRAM-p-1493567.html?rmmds=search&cur_warehouse=CN) (camera)
* [NodeMCU ESP8266](https://www.aliexpress.com/item/32647690484.html?spm=a2g0o.productlist.0.0.26545f8awSsKZk&algo_pvid=5e23965a-c252-4ace-ab09-985ef20ae868&algo_expid=5e23965a-c252-4ace-ab09-985ef20ae868-0&btsid=c5f1c19a-0fa2-4496-9d01-82cb1a8de6a2&ws_ab_test=searchweb0_0,searchweb201602_9,searchweb201603_55) (wireless receiver for cameras)

## Why have two ESP32-Cams in the headset?
It allows a lot of code reuse from the similar setup in the controllers and other body parts, gets a similar latency to them (compared to directly wiring cameras to the SBC), and the two cameras can be synchronized with one or two wires between the two ESP32-Cam modules anyway.

## Alternatives:
### Single ESP32-Cam with mirror stereo setup
The mirrors would weigh and cost more than a second ESP32-Cam and requires precision grinding to get one of the angles right. It also halves the resolution of each "eye". Advantage is that it's automatically synchronized and allows simpler code (no synchronization, nor a "slave" ESP32-Cam without IMU)

### Directly wiring two OV2640s to the SBC
Uses many pins, and yours truly (Dekker3D) isn't sure how many it would take in total. The IMU still has to be wired up too, and it also requires some extra code specifically for the cameras and IMU.