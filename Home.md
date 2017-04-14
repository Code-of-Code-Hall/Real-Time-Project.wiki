# Raspberry Pi automated watering device

## Introduction

As part of the real-time embedded systems programming course at the University of Glasgow students were asked to utilize the raspberry pi (RPI) to measure a physical value, plot it on a screen and allow mouse interaction to change parameters. The sampling rate should be at least 100Hz. Team 11, which was comprised of students Ronan O’Connell, Neil Convery and Stylianos Sarrigiannidis, set out to create an automated plant watering system. In this wiki page you can find a detailed description of the hardware and software used, a video showing a working system and possible ways to improve the design. The wiki hopefully provides sufficient information to make this project easily reproducible. 

## General Components (not project specific)

* Raspberry Pi
* Internet connection to download necessary packages to the RPI and access it remotely through Secure Shell (SSH).
* Lilliput LCD display 
* Mouse and Keyboard to connect to RPI (optional but makes life easier)
* Computer with a Printed Circuit Board (PCB) design software (we used Eagle)
* Soldering Iron and solder

## Initial Design 

![](https://github.com/Code-of-Code-Hall/images/blob/master/Figure1.PNG?raw=true)
Figure 1: Solidworks rendering of initial design

The DIY humidity sensor relays soil humidity data to the raspberry pi through an ADC on a PCB. If the incoming data is below a pre-defined minimum humidity threshold the solenoid valve is opened and the plant is watered. As soon as the soil humidity exceeds a pre-defined maximum humidity value the valve is closed and water flow stops. The collected data is also depicted on a virtual interface to provide insight into the real-time state of the soil. 

## Hardware

A PCB (with ADC) was designed and printed to attach to the 24 pin connector of the Raspberry Pi. The external components (solenoid valve and humidity sensor) receiving and transmitting information to the RPI through the PCB were also either designed or bought in.

### PCB and Components

* (x1) MCP3008P AD Converter
* (x1) 26 pin on GPIO Header
* (x1) 1kΩ Resistor
* (x1) 150kΩ Resistor
* (x1) BC547 Transistor 
* (x1) HE721C0510 Reed Relay 
* (x1) 2mm DC Barrel Jack 
* (x2) IC sockets
* (x2) 0.1μF Ceramic Capacitor
* (x2) 2 pin BDM Header
* (x2) 5.1V Zener Diode

![](https://github.com/Code-of-Code-Hall/images/blob/master/Figure2.PNG?raw=true)
Figure 2: A schematic of the PCB 

### External Hardware and Components

* (x1) 2L Plastic Bottle
* (x1) 1m Washing Machine Hose
* (x1) Piece of Insulating Rubber
* (x1) 12V Solenoid Valve
* (x1) 12V DC Supply
* (x1) Pencil Eraser
* (x1) Roll of Jumper Wire
* (x2) Jubilee Clips
* (x2) Iron Nails

The sensing probe was manufactured by inserting the two nails into the insulating material so that the nails were parallel and roughly 1cm apart. Care was taken to ensure that the nails were not in contact with each other at any point. Wires were then soldered onto the nails so that the probe could be connected to the jumpers on the PCB before the top of the probe was sealed in plastic to ensure it was watertight. An image of the finished probe can be seen in figure 2, with a schematic showing the working principle of the voltage divider in figure 3.

![](https://github.com/Code-of-Code-Hall/images/blob/master/Figure3.PNG?raw=true)



