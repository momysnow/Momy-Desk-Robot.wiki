
# Installation Guide

1. **Install Arduino IDE**: 
   - Download and install [Arduino IDE](https://www.arduino.cc/en/software) on your PC.

2. **Download Project**:
   - Visit [Freenove_ESP32_S3_WROOM_Board](https://github.com/Freenove/Freenove_ESP32_S3_WROOM_Board) and download the project.

3. **Follow Installation Tutorial**:
   - Open the file [Freenove_ESP32_S3_WROOM_Board/C/C_Tutorial.pdf](https://github.com/Freenove/Freenove_ESP32_S3_WROOM_Board/blob/main/C/C_Tutorial.pdf) and follow the installation tutorial provided.

4. **Driver Installation**:
   - Install the driver from [Freenove_ESP32_S3_WROVER_Board/CH343](https://github.com/Freenove/Freenove_ESP32_S3_WROOM_Board/tree/main/CH343), choosing the appropriate one for your PC's operating system.

5. **Configure Arduino IDE**:
   - Open Arduino IDE and go to `File` -> `Preferences`.
   - Paste this link: https://raw.githubusercontent.com/espressif/arduino-esp32/ghpages/package_esp32_index.json into `Additional Boards Manager URLs` and click `OK`.
   - Go to `Tools` -> `Boards Manager` and search for "esp32". Install the library.
   - Connect your board to the computer via UART.
   - Go to `Tools` -> `Upload mode` and select `UART`.
   - Set `Upload Speed` to `115200`.
   - Choose the board "ESP32S3 Dev Module" and select the appropriate port.

6. **Additional Settings**:
   - After following the tutorial, adjust these settings:
     - Go to `Tools` -> `Flash size` and select `8MB`.
     - Set `Partition scheme` to `Partition scheme 8M with spiffs`.
     - Select `Octal SPI PSRAM` under `PSRAM` in Tools.

7. **Library Installation**:
   - Install the following libraries via Library Manager:
     - [TFT_eSPI](https://www.arduino.cc/reference/en/libraries/tft_espi/)
     - [DHT sensor](https://www.arduino.cc/reference/en/libraries/dht-sensor-library/)
     - [ESP32Servo](https://www.arduino.cc/reference/en/libraries/esp32servo/)
     - [PubSubClient](https://www.arduino.cc/reference/en/libraries/pubsubclient/)
     - [SimpleTimer](https://www.arduino.cc/reference/en/libraries/simpletimer/)
     - [WiFiManager](https://www.arduino.cc/reference/en/libraries/wifimanager/)
     - [Adafruit_Sensor](https://github.com/adafruit/Adafruit_Sensor)

8. **Final Steps**:
   - Install the project [Momy-Desk-Robot](https://github.com/momysnow/Momy-Desk-Robot).
   - Navigate to [utilities_code](https://github.com/momysnow/Momy-Desk-Robot/tree/d9a8f7b99a3cd010917d9534d3c426a38cb668e5/utilities_code), copy [User_Setup.h](https://github.com/momysnow/Momy-Desk-Robot/blob/d9a8f7b99a3cd010917d9534d3c426a38cb668e5/utilities_code/User_Setup.h), and paste it into the library folder [TFT_eSPI](https://www.arduino.cc/reference/en/libraries/tft_espi/), overwriting the existing file.
   - Open the folder [boot](https://github.com/momysnow/Momy-Desk-Robot/tree/main/boot) and open [boot.ino](https://github.com/momysnow/Momy-Desk-Robot/blob/main/boot/boot.ino).
   - Upload the file to your ESP32S3, ensuring you select the correct port and board type, then click `Upload`.

# Additional Firmware Details
## Libraries
### to install
* [TFT_eSPI](https://www.arduino.cc/reference/en/libraries/tft_espi/)
* [DHT sensor](https://www.arduino.cc/reference/en/libraries/dht-sensor-library/)
* [Adafruit PWM Servo Driver Library](https://www.arduino.cc/reference/en/libraries/adafruit-pwm-servo-driver-library/)
* [PubSubClient](https://www.arduino.cc/reference/en/libraries/pubsubclient/)
* [SimpleTimer](https://www.arduino.cc/reference/en/libraries/simpletimer/)
* [WiFiManager](https://www.arduino.cc/reference/en/libraries/wifimanager/)
* [Adafruit_Sensor](https://github.com/adafruit/Adafruit_Sensor/)
* [ArduinoJson](https://www.arduino.cc/reference/en/libraries/arduinojson/)

### included with ESP32 board support
* [SD_MMC](https://github.com/espressif/arduino-esp32/tree/master/libraries/SD_MMC/)
* [Preferences]()
* [ArduinoOTA]()
* [EEPROM]()
* [WiFiClient]()
* [WiFi]()
* [HTTPClient]()
* [SPIFFS]()
* [driver/i2s]()
* [FS]()

## Code workflow

### Introduction
The code is divided into two fundamental parts: setup and tasks. The setup initializes all components, checks for possible errors, and allows setting up all parts correctly. The tasks, on the other hand, are the beating heart of the robot, enabling the management of all its activities.

### Explanation of Tasks

The code utilizes the FreeRTOS operating system to manage tasks concurrently. The main tasks are:

<img
	src="https://github.com/momysnow/Momy-Desk-Robot/blob/9cd676a19303dc9f7cd940ccb0e60dfe23d9fb6a/image/tutorial/firmware/task.jpg"
	alt="firmware task"
	width="1000px"
/>

1. **AnimationTask**: This task manages the animations of the device's eyes. It alternates between an appearance of open eyes and closed eyes.

2. **temp_sensorTask**: This task constantly monitors the temperature and, if it detects a critical temperature, displays a warning image on the display and puts the device into sleep mode to conserve energy.

3. **TouchTask**: This task manages interaction with the touchscreen. It monitors touch on the touchscreen and, if it detects a touch above a certain threshold, performs an animation and updates the emotional state of the device.

4. **StreamVideoTask**: This task manages the continuous loading of images from the camera to a remote server.

5. **EmotionTask**: This task handles the processing of the device's emotions. Currently, it appears to be empty and requires implementation.

6. **AudioStreamTask**: Coming soon.

### Explanation of Features
<img
	src="https://github.com/momysnow/Momy-Desk-Robot/blob/9cd676a19303dc9f7cd940ccb0e60dfe23d9fb6a/image/tutorial/firmware/features.jpg"
	alt="firmware features"
	width="800px"
/>