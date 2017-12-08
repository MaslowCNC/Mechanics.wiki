# Maslow CNC Functional Block Diagram

The purpose of this wiki page is to provide the community with a visual aid of the Maslow CNC System in the form of a high level Functional Block Diagram. It is hoped this will aid understanding, promote widespread adoption of the system and reduce the time it takes to start making the projects of the future.

Each of the key building blocks of the Maslow CNC system are outlined in the Function Block Diagram. Further detail will be provided for each of the building blocks for those members of the community that want to understand the nitty gritty of how everything works so that they may adapt it to their purposes or use it as a guide with trouble shooting.

![overview](https://github.com/insoleaf/images/raw/master/MaslowCNCFunctionalDiagramV0.3.jpeg)


## Maslow CNC Motor Shield

The Maslow CNC Motor Shield is the bridge between the Maslow CNC firmware running on the Arduino Mega Compatible 2560 and the DC motors that are to be controlled.

The Maslow CNC Motor Shield is composed of the following functional blocks


### H-Bridge Driver

The Maslow CNC Motor Shield has two ST L298P H-Bridge Driver Chips. Each Driver Chip can Control two DC motors independently meaning that is possible to control up to four DC motors from the Motor Control Shield. 

The purpose of a H-Bridge Driver is to allow the firmware running on the Arduino


![overview](https://github.com/insoleaf/images/raw/master/L298PHBridgeExplanation.png)