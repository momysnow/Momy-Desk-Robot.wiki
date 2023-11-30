# Pins Connections
### Screen
* 37 --> TFT_MOSI
* 36 --> TFT_SCLK
* 35 --> TFT_CS
* 48 --> TFT_DC
* 47 --> TFT_RST
* 21 --> TFT_BL

### Servos
* Head Servo --> 9
* pushL Servo --> 10
* pushR Servo --> 11
* rotateL Servo --> 12
* rotateR Servo --> 13
* Base Servo --> 14

### Microphone
* I2S_WS --> 15
* I2S_SD --> 13
* I2S_SCK --> 2

### DHT11 --> 11

# Tasks
* **Client Task (Client)**: Handles client requests for the web server.
* **Animation Task (Animation)**: Controls eye animations.
* **DHT11 Sensor Task (DHT11sensor)**: Reads temperature and humidity values from the DHT11 sensor.

# How to Use
1. Connect the hardware components as per the provided pin configuration.
2. Open the Arduino IDE and upload the code to the ESP32 board.
3. After uploading, open the Serial Monitor to view debug messages.
4. The Cubot will attempt to connect to a saved Wi-Fi network. If not found, it will start an access point.
5. Connect to the Cubot's access point and configure Wi-Fi settings through the web interface.

# Web Interface
* **Root (/):** Displays a simple message indicating the ESP32 Web Server status.
* **Wi-Fi Configuration (/wifi):** Allows the user to configure Wi-Fi settings.
* **Save Configuration (/save):** Saves Wi-Fi credentials to a file on the SD card.

# Note
* Ensure that the necessary libraries are installed before uploading the code.
* The SD card must be formatted with a FAT32 filesystem.
* The Cubot's expressive eyes animations can be observed through the TFT display.