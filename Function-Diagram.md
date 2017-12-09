# Maslow CNC Functional Block Diagram

The purpose of this wiki page is to provide the community with a visual aid with respect to the functional components of the Maslow CNC System in the form of a high level Function Block Diagram. It is hoped this will aid understanding, facilitate continuous improvement, promote widespread adoption of the system and reduce the time it takes to start making the projects of the future.

Each of the key building blocks of the Maslow CNC system are outlined in the Function Block Diagram outlined in Figure 1. Further detail will be provided for each of the building blocks for those members of the community that want to understand the nitty gritty of how everything works so that they may adapt the system to suit their needs or use it as a guide when trouble shooting. 

![overview](https://github.com/insoleaf/images/raw/master/MaslowCNCFunctionalDiagramV0.3.jpeg)
Figure 1

## Maslow CNC Motor Shield

The Maslow CNC Motor Shield is the bridge between the Maslow CNC firmware running on the Arduino Compatible Mega 2560 and the DC motors that are to be controlled.

The Maslow CNC Motor Shield is composed of the following functional blocks
 
* Arduino I/O Interface
* H-Bridge Driver
* Motor I/O interface

### Arduino I/O interface
Interface pins that connection the Maslow CNC Motor Shield with the Arduino I/O pins

### H-Bridge Driver

The purpose of a H-Bridge Driver is to allow the Maslow CNC firmware running on the Arduino to control the direction and speed of motor rotation. 

The Maslow CNC firmware determines the required direction of rotation and speed of individual motors based on where the machine has been asked to move (cutting path). These move commands are sent to the Maslow CNC Firmware from the PC Based Ground Control Software in the form of CNC G-Codes which describe the desired cutting path.

The L298P H-Bridge Driver Chip provides a very simple digital interface for controlling the Speed and direction of a Connected Motor. 

In the context of DC Motor Speed Control, the voltage applied to the DC Motor is directly proportional to the motor speed.   

![overview](https://github.com/insoleaf/images/raw/master/PWMHbridgeMotorSchematic.jpeg)

The Maslow CNC Motor Shield has two ST L298P H-Bridge Driver Chips. Each Driver Chip can Control two DC motors independently meaning that is possible to control up to four DC motors from the Motor Control Shield. 

![overview](https://github.com/insoleaf/images/raw/master/L298PHBridgeExplanation.png)

### Motor I/O Interface

Connects the Maslow CNC Motor Shield with the Motor and Encoder 