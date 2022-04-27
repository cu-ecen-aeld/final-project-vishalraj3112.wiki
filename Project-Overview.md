# Overview
## Project definition
Buildroot/yocto are the two frameworks for generating custom linux distributions for embedded devices. Using these, we can make our own linux root filesystem and an image tailored to our specific needs. With the help of these tools we will be developing an embedded linux device which reads and processes sensor inputs and transfers data wirelessly to another board which has a display and a graphical interface support. Such a device can be modified to add different types of sensors and different graphical widgets suited according to the end application. 

## Project goals and motivation
The goal of our project is to design an embedded linux device useful in multiple applications like home/commercial monitoring, automobile dashboard system which includes multiple sensor inputs to capture various parameters which might be useful in a particular application. One of our aims would be to develop the necessary device drivers needed to read sensor inputs. The other aim is to develop a client-server model which would involve sending the sensor data from the server board, to the client board which will be used for logging, displaying and controlling any other peripheral according to sensor input. For the display, we would be developing a graphical interface to give a better representation of the various parameters and also to control them. Our motivation to do this project is to understand the various aspect related to embedded linux development like device drivers for interfacing with external hardware, client-server communication to learn remote communication and control in embedded linux, custom linux distribution deployment on hardware using buildroot/yocto and GUI development for embedded linux device.

## Block Diagram
![](https://github.com/cu-ecen-aeld/final-project-vishalraj3112/blob/main/resources/project_block_diagram.png)


# Target Build System
We will be using Buildroot as the target build system for the server Beaglebone board and yocto for the client Raspberry Pi board.

# Hardware Platform
We plan to use one Raspberry Pi 3B+ as the client and one BeagleBone Black as the server.

Following other hardware peripherals will be used in the project:
- Temperature and Humidity Sensor.
- Distance Sensor (faulty). We are trying to arrange a different sensor to replace this.
- LCD Display.
- LEDs and Buttons (Stretch Goal).

# Open Source Projects Used
- [QT5 GUI library for Rpi](https://mechatronicsblog.com/cross-compile-and-deploy-qt-5-12-for-raspberry-pi/).
- [I2C driver](https://www.kernel.org/doc/Documentation/i2c/dev-interface).
- [GPIO driver for Yocto](https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git/.)

# Previously Discussed Content
- Server-Client Socket communication from Assignment 5
- Build scripts for Buildroot and Yocto.
- Cross compilation for Buildroot and Yocto.

# New Content
- Interfacing with the Temperature & Humidity Sensor using I2C driver.
- Interfacing with the Distance Sensor using I2C driver. (The distance sensor is faulty. We are trying to arrange a different sensor to replace it)
- Interfacing with the LCD with I2C driver/DSI/HDMI.
- Developing GUI for the display on C/C++ open source framework.
- Interfacing with the LEDs and Buttons using GPIO (Stretch Goal).

# Shared Material
- NA

# Source Code Organization
- [Buildroot repository for server](https://github.com/cu-ecen-aeld/final-project-Anshul-99).
- [Yocto repository for client](https://github.com/cu-ecen-aeld/final-project-vishalraj3112.git).
- [Shared application code repository](https://github.com/cu-ecen-aeld/finalproject-vishal-anshul-shared).

# Group Overview

## Team project members:
### Anshul Somani:
- Interfacing temperature and humidity sensor (Si7021).
- Interfacing distance sensor (SparkX Distance Sensor - TMF8801 (Qwiic)). (The distance sensor is faulty. We are trying to arrange a different sensor to replace it)
- Client socket communication for Raspberry Pi 3B+
- Developing the Buildroot image for BeagleBone Black.
- Interfacing the sensor and server socket code. 

### Vishal Raj:
- Graphical user interface code for raspberry pi.
- Client socket communication code for Raspberrypi .
- Yocto image development for raspberrypi.
- QT5 library configuration and setup for yocto.
- GUI development environment setup on host.

# Schedule Page
[Project schedule](https://github.com/cu-ecen-aeld/final-project-vishalraj3112/wiki/Project-Schedule).

# Student Video Demos
[Vishal's final project video wiki page](https://github.com/cu-ecen-aeld/final-project-vishalraj3112/wiki/Vishal's-final-project-video)

