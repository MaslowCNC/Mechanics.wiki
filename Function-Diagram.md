# Maslow CNC Functional Block Diagram

The purpose of this wiki page is to provide the community with a visual aid of the Maslow CNC System in the form of a high level Functional Block Diagram. It is hoped this will aid understanding, facilitate continuous improvement, promote widespread adoption of the system and reduce the time it takes to start making the projects of the future.

Each of the key building blocks of the Maslow CNC system are outlined in the Function Block Diagram outlined in Figure 1. Further detail will be provided for each of the building blocks for those members of the community that want to understand the nitty gritty of how everything works so that they may adapt it to their purposes or use it as a guide when trouble shooting. 

![overview](https://github.com/insoleaf/images/raw/master/MaslowCNCFunctionalDiagramV0.3.jpeg)
Figure 1

## Maslow CNC Motor Shield

The Maslow CNC Motor Shield is the bridge between the Maslow CNC firmware running on the Arduino Compatible Mega 2560 and the DC motors that are to be controlled.

The Maslow CNC Motor Shield is composed of the following functional blocks
 
* Arduino I/O Interface
* H-Bridge Driver
* Axis Interface Header

   
*H-Bridge Driver    Hardware to control the direction and speed of the connected DC Motors
*Axis Interface header   Connects the Maslow CNC Motor Shield with the Motor and Encoder 

### Arduino I/O interface
Interface pins that connection the Maslow CNC Motor Shield with the Arduino I/O pins

### H-Bridge Driver
The purpose of a H-Bridge Driver is to allow the Maslow CNC firmware running on the Arduino to control the direction and speed of motor rotation in order to achieve the desired positioning of the system based on the G-Code commands sent  to the Arduino firmware from the Ground Control Software running on a connected PC. 

Figure 3 outlines a simplified picture of the H-Bridge Driver 


Figure 3

The Maslow CNC Motor Shield has two ST L298P H-Bridge Driver Chips. Each Driver Chip can Control two DC motors independently meaning that is possible to control up to four DC motors from the Motor Control Shield. 

![overview](https://github.com/insoleaf/images/raw/master/L298PHBridgeExplanation.png)

### Axis Interface Header

Connects the Maslow CNC Motor Shield with the Motor and Encoder 