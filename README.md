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


## Licenciamiento propuesto — en revisión

El esquema descrito en
[`LICENCIAMIENTO_PROPUESTO.md`](LICENCIAMIENTO_PROPUESTO.md) es una **propuesta
en revisión**. Todavía no constituye una política institucional aprobada ni una
concesión definitiva de licencia. Debe ser validado por las unidades jurídica
y de transferencia tecnológica de la Universidad del Desarrollo antes de su
adopción.

El archivo [`LICENSE`](LICENSE) existente (CC BY-NC 4.0) no se modifica y sigue
vigente mientras la revisión no concluya.

Mientras esa revisión no termine, no debe asumirse que los logos, marcas,
código, documentación o datos de este repositorio pueden reutilizarse bajo las
licencias propuestas.

**Aviso de uso:** los diseños, prototipos, software y firmware de este proyecto
se proporcionan tal como están y sin garantía, conforme a la licencia
aplicable. Su publicación no constituye certificación de seguridad,
rendimiento ni idoneidad para un uso particular. Quien fabrique, modifique,
integre u opere estos materiales fuera de una actividad expresamente
supervisada por C+/UDD debe realizar su propia evaluación técnica, de
seguridad y regulatoria. Este aviso no agrega restricciones a los derechos
concedidos por la licencia abierta.
