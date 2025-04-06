# Motion Sensor Based Applicance Control System
 

## Overview
The Distributed Sensor-Control System is a project designed to enable cooperative control using two Raspberry Pi 4B devices. The primary goal is to detect motion using PIR sensors on both devices and coordinate actions via the CAN protocol using MCP2515 modules. When the Client Pi detects motion at the entrance, it signals the Server Pi to turn on a DC motor (representing a ventilation fan) and an LED (representing a light). Afterward, the Server Pi uses its own motion sensor to detect when the person exits and then turns off the motor and LED. This system is built using the Yocto Project, providing a lightweight and customizable Linux build tailored for embedded hardware and real-time control over CAN.

## Project Goals
Detect and respond to human motion using PIR sensors on two Raspberry Pi 4B boards.

Enable bidirectional communication between devices using the CAN protocol via MCP2515 SPI modules.

Trigger GPIO-controlled actuators (DC motor via relay and LED) on the Server Pi in response to motion detected by the Client Pi.

Implement a state-driven system where the Server Pi activates only after receiving a motion signal from the Client Pi.

Utilize custom I2C and GPIO drivers to interface with PIR sensors and control hardware components.

Design and develop a user-space daemon to manage motion detection and actuator control using poll() and timerfd.

Use the Yocto Project to generate a lightweight, custom Linux image tailored for Raspberry Pi 4B, including all necessary drivers and services.

## Block Diagram
<img src="https://github.com/user-attachments/assets/2c80886f-3c7d-44a6-9cc7-9b792300b791" alt="Flowchart" width="600"/>


## Target Build System
Yocto is the chosen build system for this project to create a minimal, customized Linux distribution for the Raspberry Pi 4.

## Hardware Platform
Hardware Platform: Raspberry Pi 4
Support: The project is supported using the Yocto Project, which provides full Board Support Package (BSP) support for Raspberry Pi 4 via the meta-raspberrypi layer. This includes kernel configuration and device tree support for SPI (MCP2515 CAN modules), GPIO, and I2C interfaces required for motion detection and actuator control.
Documentation: [Yocto Raspberry Pi Support Documentation](https://github.com/agherzan/meta-raspberrypi)
Hardware Requirements: Two Raspberry Pi 4 boards, each connected to a PIR motion sensor. The Server Pi also includes a relay-controlled DC motor and an LED, all controlled via GPIO.

## Open Source Projects Used


## Previously Discussed Content
Yocto: Covered in yocto bringup assignment 6.
Concepts of Sleep and timers.
Creating standalone linux distribution with Yocto that links to git repositories.

## New Content
MCP2515 CAN Controller Integration: This project introduces the use of the MCP2515 SPI-based CAN controller, which was not part of any prior coursework. It includes kernel-level driver configuration, SPI interface setup, and device tree overlays for SocketCAN support.

Multi-board Event Coordination: Unlike previous single-device projects, this system requires synchronized behavior across multiple devices, including initiation, response, and state management.

Real-Time Motion Sensor Integration via I2C: PIR motion sensors are interfaced using I2C with custom GPIO or character driver extensions, providing interrupt or polling-based event detection.

GPIO Control of Actuators (Relay + LED): This includes safe activation and shutdown of external devices like a DC motor via relay and LEDs, using user-space GPIO interfaces and daemon control logic.

Custom Yocto Layer (meta-distributed-control): A brand new layer is created from scratch to include drivers, configuration fragments, systemd units, and daemon recipes for both client and server functionality.

## Shared Material


## Source Code Organization


## Group Overview


## Schedule Page


## Demo Video Links

