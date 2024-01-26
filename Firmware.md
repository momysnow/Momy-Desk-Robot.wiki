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
### to install
* [TFT_eSPI](https://www.arduino.cc/reference/en/libraries/tft_espi/)
* [DHT sensor](https://www.arduino.cc/reference/en/libraries/dht-sensor-library/)
* [ESP32Servo](https://www.arduino.cc/reference/en/libraries/esp32servo/)
* [PubSubClient](https://www.arduino.cc/reference/en/libraries/pubsubclient/)
* [SimpleTimer](https://www.arduino.cc/reference/en/libraries/simpletimer/)
* [WiFiManager](https://www.arduino.cc/reference/en/libraries/wifimanager/)
* [WiFiManager](https://www.arduino.cc/reference/en/libraries/wifimanager/)
* [WiFiManager](https://www.arduino.cc/reference/en/libraries/wifimanager/)

### included with ESP32 board support
* [SD_MMC](https://github.com/espressif/arduino-esp32/tree/master/libraries/SD_MMC)
* [Preferences]()
* [ArduinoOTA]()
* [EEPROM]()
* [WiFiClient]()
* [WiFi]()
* [HTTPClient]()
* [SPIFFS]()
* [driver/i2s]()
* [FS]()

### Setup
Go into the TFT_eSPI folder and paste this [file](https://github.com/momysnow/Momy-Desk-Robot/blob/d9a8f7b99a3cd010917d9534d3c426a38cb668e5/utilities_code/User_Setup.h), for replace with the new version preconfigured with the parameters and pin for the screen.

# Pins Connections
Constantly check because it is not yet defined:
https://www.canva.com/design/DAF3osjA1BU/6gnbjp2SR3YUcZbQxM9d_Q/edit?utm_content=DAF3osjA1BU&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton