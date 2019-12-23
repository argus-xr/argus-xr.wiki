# Tracking Hardware

## Goals
* Inside-out tracking
* Full-body tracking
* Option for AR passthrough

## Current plans
* Fusion of IMUs (fast response) and shared VSLAM map (accuracy)
* ESP-Cam modules streaming to a SBC over wireless connection
* Two cameras on headset, one on each controller

## Product links
* [ESP32-Cam](https://www.aliexpress.com/item/33002112079.html?spm=a2g0s.9042311.0.0.44904c4dNOZ3Zs) (wireless camera module)
* [MPU-6050](https://www.aliexpress.com/item/2035926647.html?spm=a2g0o.productlist.0.0.67cf6b43uGotAs&algo_pvid=4fc494a2-ff27-4f18-8fc2-5021cc8ae1e2&algo_expid=4fc494a2-ff27-4f18-8fc2-5021cc8ae1e2-5&btsid=49702823-e82e-4e6b-819c-aeaf961ebd58&ws_ab_test=searchweb0_0,searchweb201602_9,searchweb201603_55) (IMU)
* [OV2640](https://www.aliexpress.com/item/33031337686.html?spm=a2g0o.productlist.0.0.78c279a7RA5l7P&algo_pvid=7b912c3f-91b4-4fdd-a677-3dbb5a973e37&algo_expid=7b912c3f-91b4-4fdd-a677-3dbb5a973e37-0&btsid=4cfa495b-30a8-4e89-a515-e6db519392a4&ws_ab_test=searchweb0_0,searchweb201602_9,searchweb201603_55) (binocular camera)