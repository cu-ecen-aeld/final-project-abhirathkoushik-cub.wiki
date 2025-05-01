# Overview
This page provide's an overview of Abhirath's contribution to the AESD Final Project

# Video Outline
Video Link: https://drive.google.com/file/d/1BJ1Vsr_-eM6pcJvde3M1yMZORFtbMPDU/view?usp=sharing

The video demonstrates
* Project Overview
* Hardware Setup 
* Project Application - Client File
* Project Application - Server File
* Live Working Demonstration

# Challenges
* We faced some issues in the Socket CAN state transitions from receiving can frames to transmission for bi-directional communication. The issue was due to CAN frames already present in the socket buffer that had to be drained before receiving the new frames.
* While using candump and cansend commands from can-utils utility, we faced issues in terminating the candump command. This was required again to switch from receiving can frames to transmission. 

# Lessons Learned
* Learnt about the CAN protocol, its setup and configuration (including can-utils and SocketCAN methods)
* Learnt about I2C-based Proximity Sensor interfacing and configuration using ioctl-based communication
* Learnt about the Yocto custom layers and how it can be integrated to enable the I2C, SPI and CAN protocols 