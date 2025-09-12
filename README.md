# HIRI PRO - Environmental Monitor

A portable device for monitoring air quality (PM2.5, temperature, and humidity). It features an OLED display, data logging to an SD card, and a web interface for data access.

## Features

*   Real-time monitoring of PM2.5, temperature, and humidity.
*   OLED display with a menu system.
*   Data logging to a CSV file on an SD card.
*   WiFi access point for managing files on the SD card (download, delete, upload).
*   Status indicator LED (Neopixel).
*   Battery level monitoring.

## Hardware

*   ESP32
*   PMS5003 sensor
*   DS3231 RTC
*   SSD1306 OLED Display
*   SD Card Reader
*   SIM7600 GSM module (optional/future feature)
*   Adafruit NeoPixel
*   Push buttons

## Installation

1.  Install the Arduino IDE and the ESP32 board manager.
2.  Install the required libraries:
    *   TinyGSM
    *   U8g2
    *   RTClib
    *   Adafruit_NeoPixel
    *   OneButton
    *   WebServer
3.  Connect the hardware as per the pin definitions in the code.
4.  Upload the `.ino` files to the ESP32.

## Usage

*   Use the buttons to navigate the on-screen menu.
*   Connect to the "HIRI_SD1" WiFi network (password: `12345678`) to access the file manager.

## License

This project is licensed under the Creative Commons Attribution-NonCommercial 4.0 International License - see the [LICENSE](LICENSE) file for details.
