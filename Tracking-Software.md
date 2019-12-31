# Tracking Software

## Brainstorming
* ESP32-Cams handle IMU integration and send pose updates
* ESP32-Cams stream compressed video over Wi-Fi to SBC processor (or tethered computer?)
* SBC processor performs SLAM

### Questions
* Does the SLAM data need to feed back into the IMU integration on the ESP32-Cams?
* How much SBC processing power is needed for SLAM?
* How would SLAM scale to multiple processors?

## APIs
* [ESP32-Cam repository](https://github.com/espressif/esp32-camera)

## Existing Software
* [OpenVSLAM](https://github.com/xdspacelab/openvslam) [(docs)](https://openvslam.readthedocs.io/) [(ROS)](https://openvslam.readthedocs.io/en/master/ros_package.html)
* [ORB_SLAM2](https://github.com/raulmur/ORB_SLAM2) [(ROS)](https://github.com/appliedAI-Initiative/orb_slam_2_ros)
* [LSD-SLAM](https://github.com/tum-vision/lsd_slam) [(rolling shutter)](https://github.com/FirefoxMetzger/lsd_slam) [(rolling shutter 2)](https://github.com/jaehak/rrd_slam)
* [DSO](https://github.com/JakobEngel/dso) [(ROS)](https://github.com/JakobEngel/dso_ros)


## Research Papers
* [Direct semi-dense SLAM for rolling shutter cameras](https://ieeexplore.ieee.org/document/7487263)
* [Direct Sparse Odometry with Rolling Shutter](https://eccv2018.org/openaccess/content_ECCV_2018/papers/David_Schubert_Direct_Sparse_Odometry_ECCV_2018_paper.pdf)