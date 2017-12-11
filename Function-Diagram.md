# Maslow CNC Functional Block Diagram

The purpose of this wiki page is to provide the community with a visual aid with respect to the functional components of the Maslow CNC System in the form of a high level Function Block Diagram. It is hoped this will aid understanding, facilitate continuous improvement, promote widespread adoption of the system and reduce the time it takes to start making the projects of the future.

Each of the key building blocks of the Maslow CNC system are outlined in the Function Block Diagram shown in Figure 1. Further detail will be provided for each of the building blocks for those members of the community that want to understand the nitty gritty of how everything works so that they may adapt the system to suit their needs or use it as a guide when trouble shooting. 

![overview](https://github.com/insoleaf/images/raw/master/MaslowCNCFunctionalDiagramV0.3.jpeg)

_**Figure 1**_

## Maslow CNC Motor Shield

The Maslow CNC Motor Shield is the bridge between the Maslow CNC firmware running on an Arduino Compatible Mega 2560 and the DC motors that are to be controlled. Figure 1 details the electronic schematic of the Maslow CNC Motor Control Shield



_**Figure 2**_



The Maslow CNC Motor Shield is composed of the following functional blocks
 
* Arduino I/O Interface
* H-Bridge Driver
* Motor I/O interface

### Arduino I/O interface
Interface pins that connection the Maslow CNC Motor Shield with the Arduino I/O pins

### H-Bridge Driver

The purpose of the H-Bridge Driver is to allow the Maslow CNC firmware running on the Arduino to control the direction and speed of motor rotation.

The Maslow CNC firmware determines the required direction of rotation and speed of individual motors based on where the machine has been asked to move (cutting path). These move commands are sent to the Maslow CNC Firmware from the PC Based Ground Control Software in the form of CNC G-Codes which describe the desired cutting path. These are interpreted by the CNC Firmware and digital signals are sent to the H-Bridge driver IC. On the H-Bridge driver chip, 2 digital inputs are allocated for the Motor State (Forward, Reverse, Freewheel, Halt) and 1 digital input to control the motor speed.

In the context of DC Motor Speed Control, the voltage applied to the DC Motor is directly proportional to the motor speed. In the Digital Domain the speed of the motor can be controlled by regulating the effective or average voltage that the motor sees by applying a technique known as pulse width modulation. This is illustrated in Figure 3. It shows that by varying the width of the on pulse for a fixed period the effective supply rail voltage seen by the motor can be changed and hence the speed of the motor can be controlled.

![overview](https://github.com/insoleaf/images/raw/master/PWMHbridgeMotorSchematic.jpeg)

_**Figure 3**_

For those not familiar with Pulse Width Modulation (PWM) lets go over some basics that will explain how it works. More detail of how this signal is generated will be provided in the Firmware sections of this Wiki. 

A pulse is an electronic signal that is of finite duration, has a beginning and end and a time from beginning to end that can be measured. These finite pulses have a finite length in time which is considerably small. We refer to Ton as the finite length of time the electrical signal was present i.e held in the high state (ON, Logical "1"). We refer to Toff as the finite length of time the electrical signal was not present i.e held in the low stage (OFF, Logical "0").

When the electrical signal is held in the high state (ON, Logical "1") for a fixed period of time 'Ton' without changing the frequency of the signal we say the width of the pulse has been modulated and hence the name Pulse Width Modulation.

![overview](https://github.com/insoleaf/images/raw/master/PWMImage2.png)
![overview](https://github.com/insoleaf/images/raw/master/PWMImage3.jpeg)

The L298P H-Bridge Driver Chip provides a very simple digital interface for controlling the Speed and direction of a Connected Motor. The Maslow CNC Motor Shield has two ST L298P H-Bridge Driver Chips. Each Driver Chip can Control two DC motors independently meaning that is possible to control up to four DC motors from the Motor Control Shield. Figure 4 is a schematic of the internal composition of the L298P h-Bridge Driver. The markup on this schematic is used to explain 

![overview](https://github.com/insoleaf/images/raw/master/L298PHBridgeExplanationV0.1.jpeg)

_**Figure 4**_

### Motor I/O Interface

Connects the Maslow CNC Motor Shield with the Motor and Encoder 