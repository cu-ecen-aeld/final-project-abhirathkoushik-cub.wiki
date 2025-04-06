# 🚦 Motion Sensor-Based Appliance Control System

---

## 📝 Overview

The **Motion Sensor-Based Appliance Control System** is a project designed to enable cooperative control using two Raspberry Pi 4B devices. The goal is to detect motion using **PIR sensors** and coordinate appliance control using the **CAN protocol (MCP2515 over SPI)**.

- The **Client Pi** detects entrance motion and sends a signal over CAN.
- The **Server Pi** responds by turning on:
  - A **DC motor** (ventilation fan) via relay.
  - An **LED** (room light).
- The **Server Pi** then monitors for exit motion using its own PIR sensor.
  - Upon detecting exit, it powers down the motor and LED.

The system is built using the **Yocto Project**, which provides a minimal, fully customizable Linux environment suitable for embedded control applications and real-time CAN-based communication.

---

## 🎯 Project Goals

- Detect and respond to human motion using PIR sensors on two Raspberry Pi 4B boards.
- Enable **bidirectional communication** using the **CAN protocol** with **MCP2515 SPI modules**.
- Control actuators (relay and LED) using **GPIO** on the Server Pi.
- Implement a **state-driven system** triggered by Client-side motion detection.
- Interface PIR sensors using **custom I2C and GPIO drivers**.
- Develop a **user-space daemon** for event-driven control using `poll()` and `timerfd`.
- Utilize **Yocto** to generate a lightweight Linux image with integrated kernel drivers and services.

---

## 🧱 Block Diagram

<img src="https://github.com/user-attachments/assets/2c80886f-3c7d-44a6-9cc7-9b792300b791" alt="Flowchart" width="500"/>

---

## 🧰 Target Build System

**Yocto** is the chosen build system to generate a minimal and custom Linux image for the Raspberry Pi 4B.  
A custom meta-layer `meta-distributed-control` was created to manage:

- MCP2515 CAN driver and overlays  
- I2C and GPIO driver integration  
- Systemd service setup for daemon autostart  

---

## 🔌 Hardware Platform

**Platform**: Raspberry Pi 4B (2 units)

**Support**: Raspberry Pi 4B is supported via the Yocto `meta-raspberrypi` layer, which includes:

- Device tree overlays
- SPI and I2C interfaces
- MCP2515 CAN controller integration
- GPIO subsystem

**Documentation**: [Yocto Raspberry Pi Support](https://github.com/agherzan/meta-raspberrypi)

**Hardware Requirements**:
- 2 × Raspberry Pi 4B
- 2 × PIR Motion Sensors (I2C)
- 2 × MCP2515 CAN Modules (SPI)
- 1 × Relay + DC Motor (Server)
- 1 × LED (Server)

---

## 🌐 Open Source Projects Used

- [Yocto Project](https://www.yoctoproject.org) – Custom embedded Linux build system  
- [meta-raspberrypi](https://github.com/agherzan/meta-raspberrypi) – BSP layer for Raspberry Pi 4B  
- [SocketCAN](https://www.kernel.org/doc/Documentation/networking/can.txt) – CAN protocol stack in Linux  
- [can-utils](https://github.com/linux-can/can-utils) – CAN test/debug tools  
- [HC-SR501 PIR Datasheet](https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR501.pdf) – PIR sensor reference

---

## 📘 Previously Discussed Content

- **Yocto Build System** (Assignment 6 – Yocto bring-up)  
- **Character Drivers** using `open`, `ioctl`, `read`, `write`  
- **Timers & Sleep** in user-space using `timerfd`, `poll()`  
- Creating standalone Linux builds linked to GitHub repositories

---

## 🚀 New Content

- **MCP2515 CAN Controller Integration** over SPI with SocketCAN
- **Bidirectional multi-board messaging** and state sync using CAN
- **PIR Sensor integration via I2C** and GPIO event handling
- **GPIO Control of actuators** (relay and LED)
- **Custom Yocto Layer**: `meta-distributed-control` for layering, recipes, systemd units, and config fragments
- **User-space daemon** using `poll()` and `timerfd` for real-time control loop

---

## ♻️ Shared Material

This project builds on concepts from ECEN 5713 but all code, recipes, and hardware configuration were developed from scratch in Spring 2025.

Useful references:
- [Yocto Documentation](https://docs.yoctoproject.org)
- [MCP2515 Datasheet](https://handsontec.com/dataspecs/module/Networking/MCP2515%20CAN%20Module.pdf)

---

## 📁 Source Code Organization

- **Yocto Build System Repository**:  
  [`final-project-Parthvarsani13`](https://github.com/cu-ecen-aeld/final-project-Parthvarsani13)

- **CAN Daemon Application Repository**:  
  [`final-project-abhirathkoushik-cub`](https://github.com/cu-ecen-aeld/final-project-abhirathkoushik-cub)

---

## 👥 Group Overview

This project is being completed by a group of two members:

| **Team Member**       | **Responsibility**                                                                 |
|------------------------|------------------------------------------------------------------------------------|
| **Parth Varsani**      | - Yocto layer creation (`meta-distributed-control`) <br> - Kernel driver configuration for MCP2515 (CAN), GPIO (LED, relay) <br> - Server-side daemon logic and integration |
| **Abhirath Koushik**   | - Raspberry Pi 4B board bring-up <br> - PIR sensor integration over I2C <br> - Client-side CAN messaging and motion detection logic |

**Contact**:  
Parth Varsani – *parth.varsani@colorado.edu*  
Abhirath Koushik – *abhirath.koushik@colorado.edu*

---

## 📆 Schedule Page

A shared schedule and milestones for the project can be found at the [Project Schedule](https://github.com/users/abhirathkoushik-cub/projects/2).

---

## 🎥 Demo Video Links

*The links are yet to be decided as of now.*

- **Parth Varsani**: *[link]*  
- **Abhirath Koushik**: *[link]*
