# Ultrasonic Distance Measurement System using ESP32 and Blynk

## Overview

This project implements a real-time ultrasonic distance measurement system using an HC-SR04 ultrasonic sensor and an ESP32 development board. The measured distance is transmitted over Wi-Fi and displayed remotely using the Blynk IoT platform.

The system calculates the distance between the sensor and an object by measuring the time taken for ultrasonic waves to travel to the object and return after reflection.

## Features

* Real-time distance measurement
* Wireless monitoring through the Blynk mobile application
* Serial Monitor output for debugging and testing
* Suitable for IoT and automation applications
* Low-cost and easy to implement

## Hardware Components

| Component                 | Quantity |
| ------------------------- | -------- |
| ESP32 Development Board   | 1        |
| HC-SR04 Ultrasonic Sensor | 1        |
| Breadboard                | 1        |
| Jumper Wires              | Several  |
| USB Cable                 | 1        |

## Circuit Connections

| HC-SR04 Pin | ESP32 Pin |
| ----------- | --------- |
| VCC         | 5V        |
| GND         | GND       |
| TRIG        | GPIO 5    |
| ECHO        | GPIO 18   |

## Blynk Configuration

Create a template in Blynk and configure the following datastream:

| Datastream | Virtual Pin | Data Type |
| ---------- | ----------- | --------- |
| Distance   | V0          | Double    |

Recommended widgets:

* Gauge Widget
* Value Display Widget
* Chart Widget

All widgets should be linked to Virtual Pin `V0`.

## Working Principle

1. The ESP32 sends a trigger pulse to the HC-SR04 sensor.
2. The sensor emits ultrasonic waves toward an object.
3. The waves reflect back to the sensor after hitting the object.
4. The ESP32 measures the echo time.
5. Distance is calculated using the speed of sound equation:

Distance = (Time × Speed of Sound) / 2

6. The calculated distance is displayed on the Serial Monitor and uploaded to the Blynk cloud platform.

## Applications

* Obstacle Detection Robots
* Smart Parking Systems
* Industrial Automation
* Distance Monitoring Systems
* Warehouse Monitoring
* Smart Manufacturing

## Sample Serial Output

Distance: 25.34 cm
Distance: 24.98 cm
Distance: 24.75 cm
Distance: 25.12 cm

## Project Structure

```text
Ultrasonic-Distance-Blynk-ESP32/
│
├── Ultrasonic_Blynk.ino
├── README.md
├── circuit_connection.png
├── blynk_dashboard.png
├── serial_output.png
└── setup_photo.jpg
```

## Future Improvements

* Add buzzer alerts for nearby obstacles.
* Send notification alerts through Blynk.
* Display measurements on an OLED display.
* Integrate with autonomous robotic systems.

## Author

**Abishek Kumaran M**
BE Electronics and Communication Engineering
Jansons Institute of Technology, Coimbatore

## License

This project is released for educational and academic purposes.

