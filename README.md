# Intelligent Patient Bedside and Ward Safety Monitor
### Microcontroller Hackathon Project | Arduino Uno (ATmega328P)

## Overview
The Intelligent Patient Bedside and Ward Safety Monitor is an Arduino-based embedded systems prototype designed to monitor environmental conditions and patient movement in a hospital bedside environment.

The system integrates multiple sensors to identify potential environmental hazards, abnormal temperature conditions, bed-exit distance changes, and unusual tilt. Based on sensor readings, it classifies the system status into NORMAL, WARNING, CRITICAL, or HARDWARE_FAULT states and activates appropriate alerts.

## Key Features
- **Environmental Monitoring:** DHT11 measures temperature and humidity.
- **Gas Detection:** MQ-6 and MQ-7 sensors monitor gas-related analog readings.
- **Distance Monitoring:** HC-SR04 ultrasonic sensor monitors distance changes for experimental bed-exit detection.
- **Motion and Tilt Monitoring:** MPU6050 accelerometer and gyroscope module measures tilt.
- **Power-On Self-Test (POST):** Performs initial checks of connected sensors and output devices.
- **Multi-Level Alert System:** Uses four status indicators to represent normal, warning, critical, and hardware fault conditions.
- **Automated Alerts:** Buzzer and servo motor respond to detected conditions.
- **Real-Time Display:** 16x2 LCD displays temperature, humidity, sensor readings, and system status.

## Hardware Components
- Arduino Uno (ATmega328P)
- DHT11 Temperature and Humidity Sensor
- MQ-6 and MQ-7 Gas Sensors
- HC-SR04 Ultrasonic Sensor
- MPU6050 Accelerometer and Gyroscope
- 16x2 LCD Display
- SG90 Servo Motor
- Buzzer and Four Status LEDs
- Breadboard, jumper wires and power supply

## Software and Technologies
- Embedded C/C++ 
- Arduino IDE
- Sensor Interfacing
- Analog-to-Digital Conversion (ADC)
- I2C Communication
- GPIO and Digital Signal Processing
- State-Based Decision Logic

## System Working
1. Sensors collect environmental and movement-related data.
2. The Arduino Uno processes the readings at configured intervals.
3. A Power-On Self-Test checks sensor availability during initialization.
4. Sensor readings are evaluated against predefined thresholds.
5. The system determines its current operating state.
6. LCD, LEDs, buzzer, and servo provide corresponding status indications and alerts.

## Future Improvements
- Sensor calibration for more reliable measurements.
- Improved patient movement and bed-exit detection.
- Event logging and wireless monitoring.
- Optimized power consumption and battery management.
- Enhanced fault detection and recovery mechanisms.

## Disclaimer
This project is an educational hackathon prototype intended for embedded systems experimentation. It is not a certified medical device and must not be used for actual patient monitoring or clinical decision-making.

## Project Context
Developed as part of a Microcontroller Hackathon, demonstrating practical applications of microcontrollers, sensor interfacing, embedded programming, and automated alert systems.
