# Overview
## Project definition
Buildroot/yocto are the two frameworks for generating custom linux distributions for embedded devices. Using these, we can make our own linux root filesystem and an image tailored to our specific needs. With the help of these tools we will be developing an embedded linux device which reads and processes sensor inputs and transfers data wirelessly to another board which has a display and a graphical interface support. Such a device can be modified to add different types of sensors and different graphical widgets suited according to the end application. 

## Project goals and motivation
The goal of our project is to design an embedded linux device useful in multiple applications like home/commercial monitoring, automobile dashboard system which includes multiple sensor inputs to capture various parameters which might be useful in a particular application. One of our aims would be to develop the necessary device drivers needed to read sensor inputs. The other aim is to develop a client server model which would involve sending the sensor data from the client board, to the server board which will be used for logging, displaying and controlling any other peripheral according to sensor input. For the display, we would be developing a graphical interface to give a better representation of the various parameters and also to control them. Our motivation to do this project is to understand the various aspect related to embedded linux development like device drivers for interfacing with external hardware, client-server communication to learn remote communication and control in embedded linux, custom linux distribution deployment on hardware using buildroot/yocto and GUI development for embedded linux device.

## Block Diagram

# Target Build System
We will be using Buildroot as the target build system on one of the boards and Yocto as the build system on the other board. 
