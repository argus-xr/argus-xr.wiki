### Setting Up the Arduino IDE
Steps
- Download and install the [Arduino IDE](https://www.arduino.cc/en/Main/Software)
- Add https://dl.espressif.com/dl/package_esp32_index.json to additional boards manager url
- Search for ESP32 in boards manager, install "esp32 by Espressif Systems version <number>"

Remaining steps depend on your programming method.


### Libraries
ESP32 development primarily uses two libraries: 
1. **ESP-IDF (IoT Development Framework)**: the native API and official development framework for ESP32 ([Docs](https://docs.espressif.com/projects/esp-idf/en/latest/esp32)) ([Source](https://github.com/espressif/esp-idf))
2. **Arduino core for ESP32**: an implementation of Arduino APIs for ESP32, allowing cross-platform development ([Docs](https://www.arduino.cc/en/Reference/Libraries)) ([Docs 2](https://arduino-esp8266.readthedocs.io/en/latest/index.html)) ([Source](https://github.com/espressif/arduino-esp32))

* Advantages of using ESP-IDF: native, fast
* Advantages of using Arduino Core: same API as Arduino, can write cross-platform code

Reference: https://www.esp32.com/viewtopic.php?t=5669#p24664