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

## Why have two ESP32-Cams in the headset?
It allows a lot of code reuse from the similar setup in the controllers and other body parts, gets a similar latency to them (compared to directly wiring cameras to the SBC), and the two cameras can be synchronized with one or two wires between the two ESP32-Cam modules anyway.

## Alternatives:
### Single ESP32-Cam with mirror stereo setup
The mirrors would weigh and cost more than a second ESP32-Cam and requires precision grinding to get one of the angles right. It also halves the resolution of each "eye". Advantage is that it's automatically synchronized and allows simpler code (no synchronization, nor a "slave" ESP32-Cam without IMU)

### Directly wiring two OV2640s to the SBC
Uses many pins, and yours truly (Dekker3D) isn't sure how many it would take in total. The IMU still has to be wired up too, and it also requires some extra code specifically for the cameras and IMU.