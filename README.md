# Ultrasonic Distance Measurement System using ESP32 and HC-SR04

## Project Overview
This project implements a non-contact distance measurement system using an HC-SR04 ultrasonic sensor and an ESP32 microcontroller.

The system measures the distance between the sensor and nearby objects by calculating the time taken for ultrasonic waves to travel to the object and return after reflection.

The measured distance is processed by the ESP32 and displayed on the Serial Monitor.

## Components Used
- ESP32 Development Board
- HC-SR04 Ultrasonic Sensor
- Jumper Wires
- Breadboard

## Pin Connections

| HC-SR04 | ESP32 |
|---------|-------|
| VCC     | 5V    |
| GND     | GND   |
| TRIG    | GPIO 5 |
| ECHO    | GPIO 18 |

## Applications
- Obstacle Detection
- Robotics
- Smart Parking Systems
- Industrial Automation
- Distance Monitoring Systems

## Output
The measured distance is displayed in the Serial Monitor in centimeters.

## Author
Abishek Kumaran M
