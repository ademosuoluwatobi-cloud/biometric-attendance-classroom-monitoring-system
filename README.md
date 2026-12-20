# Electronic Attendance Register and Classroom Monitoring System

![Platform](https://img.shields.io/badge/Platform-ESP32-0D9488?style=flat-square) ![Storage](https://img.shields.io/badge/Storage-SPIFFS-2563EB?style=flat-square) ![Sensor](https://img.shields.io/badge/Sensor-Fingerprint-1E293B?style=flat-square) ![Dashboard](https://img.shields.io/badge/Dashboard-Local_web-7C3AED?style=flat-square)

A classroom terminal combines fingerprint attendance, a timestamped register, room monitoring and automatic fan control. The OLED gives immediate feedback while the web interface handles enrollment and review.

[Watch the demo](https://youtu.be/aAZrbNow) · [Firmware](BiometricAttendanceSystem.ino) · [Enrollment page](data/Enroll.html) · [Dashboard](data/db.html) · [Project files](https://drive.google.com/drive/folders/1yjROJJPTSvgVIOfdugzJmfqKytwY2MMx?usp=sharing)

| Completed terminal | Temperature history |
|---|---|
| ![Enclosed unit with display and fingerprint reader](media/attendance-sar-device.jpg) | ![Room temperature dashboard](media/attendance-temp-dashboard.jpg) |

## System architecture

The fingerprint module sends identification results over UART. The ESP32 reads the clock, updates the local interface and uses the temperature sensor to drive the fan logic. The web pages are separate assets stored in SPIFFS.

![Hardware wiring overview](media/attendance-wiring.jpg)

## Hardware cross-check

| Device | Firmware or build reference |
|---|---|
| Fingerprint module | R307 in the parts list. Serial interface at 57600 on pins 16 and 17. |
| Temperature and humidity | The sketch selects DHT11 on GPIO 4. The earlier parts list named DHT22. Match the library setting to the installed sensor. |
| Clock | The code instantiates RTC_DS1307. Confirm the module before using the earlier DS3231 parts list. |
| Display and cooling | I²C SSD1306 OLED, fan driver, fan and active buzzer. |

## Reproduce the build

1. Keep the [config headers](config/) and [SPIFFS data](data/) beside the Arduino sketch in a folder named BiometricAttendanceSystem. Install the ESP32 board package, Adafruit GFX, SSD1306, Fingerprint, DHT, RTClib and ArduinoJson libraries.
2. Check the sensor and clock choices above. Follow [device provisioning](PROVISIONING.md). Provision unique network and dashboard settings locally using the exact file names read by the firmware. Do not commit credentials, student records or fingerprint data.
3. Upload the sketch and filesystem image separately. Check the OLED, clock and sensor readings at 115200 baud before enrollment.
4. Use a synthetic test identity to verify enrollment, duplicate scans and restart behavior. Check that the local dashboard and physical display agree.

## Frontend / Dashboard Integration Credit

Special thanks to [Anointing Babajide](https://github.com/anointingbabajide) for helping with the frontend and dashboard integration.

Reference repository:
[Fingerprint Attendance System](https://github.com/anointingbabajide/Fingerprint-Attendance-System)

## Author

Ademosu Oluwatobi Peter
Department of Electrical and Electronic Engineering
University of Ibadan
