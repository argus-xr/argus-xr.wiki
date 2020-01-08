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
* [ORB_SLAM2](https://github.com/raulmur/ORB_SLAM2) [(ROS)](https://github.com/appliedAI-Initiative/orb_slam_2_ros) [(CUDA optimized)]](https://github.com/yunchih/ORB-SLAM2-GPU2016-final)
* [LSD-SLAM](https://github.com/tum-vision/lsd_slam) [(rolling shutter)](https://github.com/FirefoxMetzger/lsd_slam) [(rolling shutter 2)](https://github.com/jaehak/rrd_slam)
* [DSO](https://github.com/JakobEngel/dso) [(ROS)](https://github.com/JakobEngel/dso_ros)
* [rpavlik’s Kalman filter framework](https://github.com/rpavlik/UVBI-and-KalmanFramework-Standalone)


## Research Papers
* [ORB-SLAM2: an Open-Source SLAM System for Monocular, Stereo and RGB-D Cameras](https://arxiv.org/pdf/1610.06475.pdf)
* [Bags of Binary Words for Fast Place Recognition in Image Sequences](http://doriangalvez.com/papers/GalvezTRO12.pdf)
* [Direct semi-dense SLAM for rolling shutter cameras](https://ieeexplore.ieee.org/document/7487263)
* [Direct Sparse Odometry with Rolling Shutter](https://eccv2018.org/openaccess/content_ECCV_2018/papers/David_Schubert_Direct_Sparse_Odometry_ECCV_2018_paper.pdf)
* [Rolling-Shutter Modelling for Direct Visual-Inertial Odometry](https://arxiv.org/pdf/1911.01015.pdf)
* [Visual-Inertial Monocular SLAM with Map Reuse](https://arxiv.org/abs/1610.05949)

## Miscellaneous
* FreeIMU hardware and software project [(original blog)](http://www.varesano.net/projects/hardware/FreeIMU) [(code)](https://github.com/Fabio-Varesano-Association/freeimu) [(modified version)](https://github.com/mjs513/FreeIMU-Updates)
* [Wearnotch commercial motion tracking product](https://wearnotch.com/)