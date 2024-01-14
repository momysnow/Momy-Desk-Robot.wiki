# Prerequisites

## Program
* [Arduino IDE](https://www.arduino.cc/en/software)

## Boards
* [ESP32 board support](https://github.com/Freenove/Freenove_ESP32_S3_WROOM_Board) added to Arduino IDE
### Settings
* Board: ESPS3 Dev Module
* Flash size: 8MB
* Partition scheme 8M with spiffs
* Octal SPI PSRAM

## Libraries
* [TFT_eSPI library](https://github.com/Bodmer/TFT_eSPI) installed
* [DHT sensor library](https://github.com/adafruit/DHT-sensor-library) installed
* [ESP32Servo library](https://github.com/RoboticsBrno/ESP32Servo) installed
* [WebServer library](https://github.com/espressif/arduino-esp32/blob/master/libraries/WebServer/src/WebServer.h) (included with ESP32 board support)
* [SD_MMC library](https://github.com/espressif/arduino-esp32/tree/master/libraries/SD_MMC) (included with ESP32 board support)
### Setup
Go into the TFT_eSPI folder and paste this [file](https://github.com/momysnow/Momy-Desk-Robot/blob/d9a8f7b99a3cd010917d9534d3c426a38cb668e5/utilities_code/User_Setup.h), for replace with the new version preconfigured with the parameters and pin for the screen.

# Pins Connections
Constantly check because it is not yet defined:
https://www.canva.com/design/DAF3osjA1BU/6gnbjp2SR3YUcZbQxM9d_Q/edit?utm_content=DAF3osjA1BU&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton