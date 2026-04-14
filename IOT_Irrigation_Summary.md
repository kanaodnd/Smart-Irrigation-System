# Smart Irrigation System - Project Summary

## Overview
This project is a comprehensive **Smart Irrigation System** designed for precision agriculture and automated garden management. It leverages an Arduino microcontroller to integrate various sensors and actuators to monitor environmental conditions, automate watering based on soil needs, monitor water tank levels, and provide remote monitoring capabilities via the Cloud.

The project is divided into four main functional parts:

### Part 1: Automated Irrigation System
The core feature of the system is its ability to automate plant watering.
*   **Components:** Soil Moisture Sensor, 5V Relay, 120L/H Water Pump.
*   **Functionality:** A soil moisture sensor is placed in the soil. It calculates the moisture level by measuring electrical resistance. The Arduino reads this data. If the soil moisture drops below a certain threshold (dry soil), the Arduino triggers the 5V relay, which powers on the water pump to irrigate the plants. Once the soil reaches a sufficient moisture level, the pump is automatically turned off.

### Part 2: Environmental Monitoring Display
The system tracks the air conditions surrounding the plants.
*   **Components:** DHT11 Sensor, LCD 16x2 with I2C Adapter.
*   **Functionality:** A DHT11 sensor measures ambient temperature and relative humidity. These readings are continuously processed by the Arduino and displayed in real-time on a 16x2 LCD screen. The use of an I2C adapter minimizes the number of wires required for the LCD display.

### Part 3: Water Tank Level Monitoring
To ensure the system doesn't run dry, it actively monitors the water reservoir.
*   **Components:** HC-SR04 Ultrasonic Sensor, RGB LED, Resistors.
*   **Functionality:** An ultrasonic sensor (HC-SR04) is mounted at the top of the water tank. It emits sound waves to calculate the distance from the sensor to the water surface, effectively measuring how much water is left. This data is visually represented using an RGB LED:
    *   **Red:** Tank is nearly empty.
    *   **Orange/Yellow/Greenish:** Intermediate water levels.
    *   **Green:** Tank is full.

### Part 4: IoT Integration (Cloud Connectivity)
The system is upgraded to an Internet of Things (IoT) device for remote access.
*   **Components:** ESP8266 ESP-01 Wi-Fi Module, CH340 Adapter (for programming the ESP).
*   **Functionality:** The ESP8266 module is connected to the Arduino to provide Wi-Fi capabilities. The system integrates with the **Blynk** cloud platform. This allows users to remotely monitor soil moisture, temperature, humidity, and tank water levels from their smartphones. It also enables remote control of the irrigation pump via the Blynk app.

## Summary of Technologies
*   **Microcontroller:** Arduino Uno (Central Processing Unit)
*   **IoT & Cloud:** ESP8266 (Wi-Fi), Blynk Platform
*   **Sensors:** Soil Moisture Sensor (Analog), DHT11 (Digital Temp/Humidity), HC-SR04 (Ultrasonic Distance)
*   **Actuators/Outputs:** 5V Relay, Water Pump, 16x2 I2C LCD, RGB LED

This project provides an end-to-end automated and remotely accessible solution to ensure optimal plant care while minimizing water waste.
