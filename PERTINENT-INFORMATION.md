# NEED STATEMENT
    Apartment builder AB is looking for artists for wall painting . But, artists are rare to find and with few artists he 
    may not be able to meet the deadlines. He is looking for alternatives.

## Gathering pertinent information:
    The primary aim of project is to design, develop and implement automatic wall painting machine that helps to achieving 
    low cost painting. Despite the advance in robotics and its wide spreading applications, interior wall painting has 
    shared little research activities. The conceptual design of an autonomous wall painting robot is as follows
    It consists of an arm that scans the wall dimensions and is fitted on a mobile robot base to give the lateral feed 
    motion to cover the painting area. Ultrasonic sensors are fitted on the arm and the mobile base to adjust the motion 
    limits and its movement in the room area.
  
![](https://i.ytimg.com/vi/Rz8SENb2o0s/hqdefault.jpg)

## Components and sub-components required:
•	Arduino         : Arduino is an open-source electronics platform based on easy-to-use hardware and software

•	GUI (MATLAB)    : GUIs (oftenly known as graphical user interfaces or Uis(user interfaces) that provide point-and- 
                      click control of software applications, eliminating the need to learn a language or type commands in 
                      order to run the application.

•	Driver IC       : L293D is a typical Motor driver or Motor Driver IC which allows DC motor to drive on either 
                      direction.

•	Relay module and pump 

•	Dc geared motors: Geared DC motor takes electrical energy as input and mechanical energy as output, it is generally used to rotate crank, wheels etc.

•	Hose pipe

•	Hollow bar

•	Switch mode power supply(230 V AC input- 12 V DC output)

•	Roller           : generally used to paint the wall

•	Connecting wires : used to establish the electric connection between the components.

## Cost Analysis  
-----------------------------------------------------------------
    Components       |	Description	             |Cost       |
-----------------------------------------------------------------
1) DC Motor          |Flat cylinder DC motor         |  Rs.390   |
-----------------------------------------------------------------
2) Aurduino          |Generic aurduino robotic kit.  |	Rs.740   |
-----------------------------------------------------------------
3) Roller	     |Wool blend roller.	     |  Rs.230   |
-----------------------------------------------------------------
4) Connecting wires. |Multi stand wires .            |	Rs.300   |
-----------------------------------------------------------------
5) Other equipments  |	Battery ,Base stand ,Arms etc|	Rs.1500  |
-----------------------------------------------------------------

## PROTOTYPE
    ![](https://www.expo21xx.com/cipmedia/14937/5.jpg)

## Interactions :
      Arduino is connected to system through USB Port, which receives input from MATLAB GUI. Output from Arduino is fed to 
      the Dual Driver IC, which consequently controls motor 1 and 2 at required intervals. Arduino even controls pump via 
      relay, which in result actuate the motors and pump when command is provided through GUI.




