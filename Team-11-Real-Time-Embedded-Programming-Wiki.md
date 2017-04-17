# Raspberry Pi automated watering device

## Introduction

As part of the real-time embedded systems programming course at the University of Glasgow students were asked to utilize the raspberry pi (RPI) to measure a physical value, plot it on a screen and allow mouse interaction to change parameters. The sampling rate should be at least 100Hz. Team 11, which was comprised of students Ronan O’Connell (Hardware and Video), Neil Convery (Hardware and Documentation) and Stylianos Sarrigiannidis (Software and Documentation), set out to create an automated plant watering system. In this wiki page you can find a detailed description of the hardware and software used, a video showing a working system and possible ways to improve the design. The wiki hopefully provides sufficient information to make this project easily reproducible. 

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

## Setting up the Raspberry Pi

1) Enable ssh on the RPI: “sudo raspi-config”. This enables remote access to the RPI.
    + To access the RPI remotely type “ssh -X pi@pi’sIPaddress”. -X allows the use of a graphical output
        
         i) The RPI’s IP address can be found by typing “sudo ifconfig” once logged into the RPI.
        
        ii) The RPI’s IP can be found remotely by typing “ping raspberrypi.local”. This alleviates the need of having a keyboard connected to the RPI

2) Enable the SPI on the RPI: “sudo raspi-config”. This is needed for ADC-RPI communication
    + To check if everything has been enabled correctly type: “ls /dev/*spi*”. The Pi should respond with “/dev/spidev0.0 /dev/spidev0.1”

3) Download the software package management system dselect: “sudo apt-get install dselect”. This makes it easier to download and install further packages required for this project making sure that all the package dependencies are installed as well. 

4) Use “sudo dselect” or “sudo apt-get install” to download the following packages:
    + qt4-dev-tools: application development platform
    + qwt-dev: necessary for certain GUI components
    + git-all: if you want to use github to store your code and/or access code made by others in the git community. 
    + xorg: linux display server which is required for GUI applications
    + emacs: text processor for coding 
    + wiringPi: library to use RPI outputs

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

Building the humidity sensor: 
The sensing probe was manufactured by inserting the two nails into the insulating material so that the nails were parallel and roughly 1cm apart. Care was taken to ensure that the nails were not in contact with each other at any point. Wires were then soldered onto the nails so that the probe could be connected to the jumpers on the PCB before the top of the probe was sealed in plastic to ensure it was watertight. An image of the finished probe can be seen in figure 2, with a schematic showing the working principle of the voltage divider in figure 3.

![](https://github.com/Code-of-Code-Hall/images/blob/master/Figure3.PNG?raw=true)

Figure 3: Image of the humidity sensor

![](https://github.com/Code-of-Code-Hall/images/blob/master/Figure4.PNG?raw=true)

Figure 4: Working principle of voltage divider. As the soil becomes drier, the resistance of the probe increases, thus increasing the voltage measured at Vout with respect to ground.

Building the Reservoir:
Wires were soldered to the anode and cathode of the solenoid valve so that they could be connected to the jumpers on the PCB. Next, a hole was cut on the bottom of the drinks bottle to ensure that the reservoir could be refilled. The washing machine hose was fitted around the neck of the bottle (which had been wrapped in PTFE tape to ensure that the connection was watertight) and held in place with a jubilee clip. The other end of the hose was then fitted to the input of the solenoid valve which again had been wrapped in PTFE tape to ensure that it was watertight. Another jubilee clip held this connection in place.

## Software 
The software written for this project can be accessed through github: https://github.com/Code-of-Code-Hall/Real-Time-Project

Code Explained: 
1. Interfacing the ADC MCP3008 with the raspberry pi and reading. This code was based on https://github.com/halherta/RaspberryPi-mcp3008Spi
    + mcp3008Spi.h: contains the definitions of the function necessary for allowing the communication of the ADC with the RPI: 

        i. spiOpen(): is called in the constructor and opens the spidev device “devspi”. It also sets up the spidev interface.

        ii. spiClose(): is called in the destructor and closes the spidev interface

        iii. spiWriteRead(): writes data “data” of length “length” to the spidev device. Data received from the spidev device is saved into “data”

        iv. mcp3008Spi(): default constructor (SPI_MODE_0, bitsperword = 8, speed 1MHz, spifd = -1)

        v. mcp3008Spi(std::string devspi, unsigned char spiMode, unsigned int spiSpeed, unsigned char spibitsPerWord): customizable constructor

        vi. ~mcp3008Spi(): destructor

    + mcp3008Spi.cpp:  Contains the implementations of the functions defined in mcp3008Spi.h

2. Reading data from the ADC. In this project humidity data was acquired from the DIY humidity sensor described in the hardware section of this wiki. This is done by utilizing the QThread class. An ADCreader thread was created which runs in parallel with the main application. Whenever data is needed by the main program it is accessed from the thread.
    + adcreader.h: contains the definitions of variables and functions used to sample the ADC.

        i. ADCreader(): The constructor

        ii. run(): starts an infinite data acquisition loop which samples the ADC

        iii. quit(): stops the endless data acquisition loop within the thread

        iv. getData(): extracts data from the infinite data acquisition loop when called
    
    + adcreader.cpp: contains the implementations of the functions defined in adcreader.h

3. Displaying ADC data on display and triggering solenoid valve based on incoming humidity data from the ADC. Note: the qwt library is an essential prerequisite for this. The Graphical user interface (GUI) can be seen in Figure 5 below.
    + window.h: contains the definitions of the variables and functions used for displaying data and reacting to it appropriately.

        i) Window(): Constructor which sets up the GUI
   
        ii) ~Window(): Destructor which deletes the GUI

        iii) timerEvent(): a function which can be called every x ms. Inside timerEvent(), the getData() function is called which outputs the current sample acquired from the humidity sensor/ADC. The data point is then saved in a buffer which is initialized in the constructor Window(). Memmove() shifts an old data point down one memory location freeing up space for the new incoming one. The plot depicting the data is updated each time timerEvent() is called. This is also done for the upper and lower thresholds shown in Figure.. . The incoming data points are also converted into interpretable units; percentage dryness of soil in this case. This is done by dividing incoming data by (ADC value corresponding to 100% dry soil)/100 . The timerEvent() function also provides conditional information about the water present in the soil in the form of a progress bar and written updates. Most importantly, however, it relays signals to the output pin (GPIO 1) of the RPI to open and close the solenoid valve when water is or is not needed. The wiringPi library is used for this purpose.

        iv) setThresholds#(): Sets the low threshold for soil dryness i.e. soil to dry for chosen plant
	
        v) setThresholdsH#(): Set the high threshold for soil dryness i.e. soil to wet for chosen plant
	
        vi) window.cpp: contains the implementations of the function defined in adcreader.h


![](https://github.com/Code-of-Code-Hall/images/blob/master/Figure5.PNG?raw=true)       
Figure 5: GUI of qt Application

When then green line exceeds the upper threshold (blue line) the solenoid valve opens to water the plant. The solenoid valve closes again when the green line falls below the lower threshold (red line) i.e. the plant has enough water.
The user can choose the type of plant he/she would like to water by clicking on the pushbuttons on the bottom left corner. Xerophytes do not need a lot of water thus clicking on the corresponding button sets the thresholds to a high dryness value. Hygrophytes need a lot of water thus clicking on their corresponding button sets the thresholds to lower dryness values. Clicking on Mesophytes  sets the thresholds to intermediate values.
The progress bar informs the user how close percentage wise the soil dryness is to the upper threshold. This is dependent on the plant type chosen. The written update underneath comments briefly on whether or not there is sufficient water in the soil for the plant to survive. 
   

       
Note: the reason why the GUI was designed and laid out exclusively through code rather than the qtcreator is that GUIs created with qtcreator often scale badly when depicted on different displays.

4. The main function which runs the application:
    + main.cpp: constructs the window i.e. GUI, calls the timerEvent() function every 10ms and executes the application

5. A .pro file: WateringSoftware.pro. The .pro file lets “qmake”, a make-makefile tool, know which libraries, classes, functions etc. are used for this application. This is necessary for the generation of a Makefile which directs the compiler “make” on how to compile and link a program.
    + To compile the code type the following series of commands into the terminal:
 
        i) “qmake WateringSoftware.pro”
         
        ii) “make”

     + To start the program type:

         i) “sudo startx ./WateringSoftware”: to start on RPI when accessing it remotely
         
         ii) Or “sudo ./WateringSoftware”: when accessing it directly

## Test Result/Evaluation of Design

The probe was able to detect a change in resistance that occurred through varying moisture levels in the soil. This change in resistance between the two nails manifests as a measurable change in voltage across the outputs of the potential divider, which is read by the ADC. The code performs operations to manipulate the data in such a way that when the moisture of the soil drops below a certain value, the GPIO associated with the relay is set to high. The relay then completes the circuit so that the solenoid valve connects to the external 12V supply, opening the valve and allowing water to pour in. Once the moisture of the soil reaches a sufficiently high value, the GPIO is set to low, closing the relay and hence the solenoid, ensuring that no more water is introduced to the soil. The screen pf the GUI during a watering cycle can be seen in figure 6.

![](https://github.com/Code-of-Code-Hall/images/blob/master/Figure6.PNG?raw=true)
Figure 6: GUI with labels showing the valve operations.

The following youtube video provides some additional insight into the setup and operation of the automated watering system: <https://www.youtube.com/watch?v=LqJbMhZ6Usk&feature=em-share_video_user>

## Conclusion and Possible Improvements

The system operates as expected but there are some possible improvements that could be made in the future:

### Hardware

+  Redesign of the water tank assembly to make it more compact and visually appealing

### Software

+ At this stage the ADC data is not filtered in anyway. To avoid high frequency noise the data is down sampled by plotting values at a different rate to that of acquisition. This limits the range of frequencies which can be realistically resolved on a graph (reduces the Nyquist Frequency) . This smooths the resulting curve. However, additional filtering such as 50Hz removal or a moving average filter could yield an even better result. 
+ A more attractive GUI could also be designed for future versions of this prototype.











