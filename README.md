# Vehicle Telematics Black Box

ESP32 motion and GPS logger with LCD, buzzer, and a Bluetooth companion app.

A self-contained in-car unit that detects hard braking, hard acceleration, and sharp turns, and logs speed and location. Everything is built on a custom PCB designed in KiCad. The unit was road-tested in a car, and the event-detection thresholds and GPS performance were tuned from that testing.

**Status:** Complete · Last updated December 2026

## Hardware

| Part | Function |
|---|---|
| ESP32-WROOM-32D | Microcontroller, runs the firmware and the Bluetooth link |
| MPU6050 | Accelerometer and gyro, detects braking, acceleration, and turns |
| NEO-6M | GPS module, gives speed and location |
| 1602 LCD (I2C) | Shows status in the car |
| Active buzzer | Audible alert when an event is detected |

The red and green indicator LEDs from the first design were removed. The buzzer now carries the alert.

### Pin assignments

| Signal | ESP32 pin | Notes |
|---|---|---|
| MPU6050 SDA | GPIO 22 | I2C bus shared with the LCD |
| MPU6050 SCL | GPIO 23 | I2C bus shared with the LCD |
| 1602 LCD (I2C) | GPIO 22 and 23 | Same bus as the MPU6050 |
| NEO-6M GPS | GPIO 16 and 17 | Serial link |
| Active buzzer | GPIO 25 | |

## Firmware

Written in C++ in the Arduino IDE and VS Code. The design was first prototyped in Tinkercad simulation, then moved to real hardware. The MPU6050 axes are mapped to the vehicle's directions so braking, acceleration, and turning can each be told apart.

## PCB

Designed in KiCad. Gerber and drill files were exported, a ground-pour problem in the export was fixed, and the board was manufactured with the ESP32, MPU6050, GPS module, LCD, and buzzer assembled on it.

## Companion app

Written in Flutter, connected over Bluetooth, with three screens:

- **Live:** speed, G-force, and connection status
- **Events:** a list of driving events
- **History:** past trips with a safety rating

Packages: `flutter_blue_plus`, `google_maps_flutter`, `sqflite`, `permission_handler`, `intl`. Live data comes from the unit over Bluetooth; past trips are stored on the phone.

## Testing

Road-tested in a real car. The first test showed two problems: motion events triggered unreliably, and the GPS was slow to get a satellite fix. Both were resolved, with the event-detection thresholds tuned using real drive data.

| Item | Value |
|---|---|
| Hard braking threshold | 0.40 g |
| Hard acceleration threshold | 0.30 g |
| Sharp turn threshold | 0.40 g |
| GPS time to first fix (typical, per datasheet) | About 27 s cold start, about 1 s hot start |

## Future work

1. Log more drives to refine the event thresholds.
2. Add further trip statistics to the History screen.
