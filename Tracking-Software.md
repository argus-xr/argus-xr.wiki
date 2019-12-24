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


## Research Papers
