# Motion Sensor-Based Appliance Control System

---

## Overview

The **Motion Sensor-Based Appliance Control System** is a project designed to enable cooperative control using two Raspberry Pi 4 devices. The goal is to detect motion using **Proximity sensors** and coordinate appliance control using the **CAN protocol (MCP2515 over SPI)**.

- The **Server Pi** detects entrance motion and sends a signal over CAN.
- The **Client Pi** responds by turning on:
  - A **DC motor** (ventilation fan).
  - An **LED** (room light).
- The **Client Pi** then monitors for exit motion using its own Proximity sensor.
  - Upon detecting exit, it powers down the motor and LED.
  - Turns back on the Proximity sensor of the Client Pi.

The system is built using the **Yocto Project**, which provides a customizable Linux environment suitable for embedded control applications and real-time CAN-based communication.

---

## Project Goals

- Detect and respond to human motion using Proximity sensors on two Raspberry Pi 4 boards.
- Enable **bidirectional communication** using the **CAN protocol** with **MCP2515 SPI modules**.
- Control DC Fan and LED using **GPIO** on the Server Pi.
- Implement a **state-machine based system** triggered by Client-side motion detection.
- Utilize **Yocto** to generate a lightweight Linux image with integrated kernel drivers and services.

---

## Block Diagram

<img src="https://github.com/user-attachments/assets/2c80886f-3c7d-44a6-9cc7-9b792300b791" alt="Flowchart" width="500"/>

---

## Target Build System

**Yocto** is the chosen build system to generate a minimal and custom Linux image for the Raspberry Pi 4.  
A custom meta-layer `meta-distributed-control` was created to manage:

- MCP2515 CAN driver and overlays  
- I2C and GPIO driver integration  
- Systemd service setup for daemon autostart  

---

## Hardware Platform

**Platform**: Raspberry Pi 4 (2 units)

**Support**: Raspberry Pi 4 is supported via the Yocto layer, which includes:

- Device tree overlays
- SPI and I2C interfaces
- MCP2515 CAN controller integration
- GPIO subsystem

**Documentation**: [Yocto Raspberry Pi Support](https://github.com/agherzan/meta-raspberrypi)

**Hardware Requirements**:
- 2 × Raspberry Pi 4
- 2 × Proximity Sensors (I2C)
- 2 × MCP2515 CAN Modules (SPI)
- 1 × DC Motor (Server)
- 1 × LED (Server)

---

## Open Source Projects Used

- [Yocto Project](https://www.yoctoproject.org) – Custom embedded Linux build system 
- [SocketCAN](https://www.kernel.org/doc/Documentation/networking/can.txt) – CAN protocol stack in Linux  
- [can-utils](https://github.com/linux-can/can-utils) – CAN test/debug tools  

---

## Previously Discussed Content

- **Yocto Build System** (Assignment 6 – Yocto bring-up)   
- **Concepts** (Sleep and Timers, Kernel Debug techniques)
---

## New Content

- **MCP2515 CAN Controller Integration** over SPI with SocketCAN
- **Proximity Sensor integration via I2C** and GPIO event handling
- **Custom Yocto Layer**: `meta-aesd-project` for layering, recipes, systemd units, and config fragments

---

## Shared Material

This project uses yocto build setup covered in this AESD course.

- Running yocto on Raspberry Pi Yocto: https://docs.yoctoproject.org/
- Enabling CAN on Raspberry Pi Yocto: https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/Enabling-CAN-on-Raspberry-Pi-Yocto
- Datasheet of MCP2515: https://handsontec.com/dataspecs/module/Networking/MCP2515%20CAN%20Module.pdf
- I2C on Raspberry Pi Yocto: https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/Enabling-I2C-on-Raspberry-Pi-Yocto
- SPI on Raspberry Pi Yocto: https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/Enabling-SPI-on-Raspberry-Pi-Yocto
- GPIO Kernel Driver on Yocto: https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/GPIO-Kernel-Driver-on-Yocto

---

## Source Code Organization

- **Yocto Build System Repository**: [final-project-Parthvarsani13](https://github.com/cu-ecen-aeld/final-project-Parthvarsani13)

- **CAN Daemon Application Repository**: [final-project-abhirathkoushik-cub](https://github.com/cu-ecen-aeld/final-project-abhirathkoushik-cub)

---

## Group Overview

This project is being completed by a group of two members:

| **Team Member**       | **Responsibility**                                                                 |
|------------------------|------------------------------------------------------------------------------------|
| **Parth Varsani**      | - Yocto layer creation (`meta-aesd-project`) <br> - Kernel driver configuration for MCP2515 (CAN), GPIO (LED, relay) <br> - Server-side daemon logic and integration |
| **Abhirath Koushik**   | - Raspberry Pi 4 board bring-up <br> - Proximity sensor integration over I2C <br> - Client-side CAN messaging and motion detection logic |

**Contact**:  
Parth Varsani – *parth.varsani@colorado.edu*  
Abhirath Koushik – *abhirath.koushik@colorado.edu*

---

## Schedule Page

A shared schedule and milestones for the project can be found at the [Project Schedule](https://github.com/users/abhirathkoushik-cub/projects/3).

---

## Demo Video Wiki Links

*The links are yet to be decided as of now.*

- **Parth Varsani**: https://github.com/cu-ecen-aeld/final-project-Parthvarsani13/wiki/Parth's-Final-Project-Video 
- **Abhirath Koushik**: https://github.com/cu-ecen-aeld/final-project-abhirathkoushik-cub/wiki/Abhirath's-Final-Project-Video
