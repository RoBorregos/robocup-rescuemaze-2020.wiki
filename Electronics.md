
## Overview
This area is made to describe everything  related to robot electronics, used materials, schematics, etc.

We rely on EasyEDA software for both schematic and PCB development. 
## Block Diagram
To see the block diagram press **_[Here](https://github.com/RoBorregos/RoboCup_RescueMaze_2020/wiki/Block-Diagram)_**
## Power supply module
We used 3 lipo battery in the robot. The three of it had 7.4V and 1300 mhA.

Two of it were connected in parallel to increase the amperage. These one were made for the motors, because they use more amperage than the logic one, in result we had a battery of 7.4 and 2600 mhA and less space. 
On the other hand, we use only one to the logic voltage.

We use a Step Down whit display to decrease the voltage battery, becosue the voltage logic is 5V, and the motors need 6V. After accommodating the batteries, we proceed to connect the voltage to the step down and the voltage regulator of the motors

### Schematic diagram
We put all the Block T motors, separated becouse they have to have 2.0 mm width. We connected in parallel whit some cable in the finished PCB.

![image](https://github.com/RoBorregos/RoboCup_RescueMaze_2020/blob/master/Files/Power.PNG)


## Logic/programming module

For the logic, we use one battery of 7.4V and 1300 mhA.
We connected the battery to a Step Down to regulate the Voltage, becouse our logis it's 5V. 

We decided to create our own Arduino Mega, becouse if we use the normal one it usses a lot of space in the robot. And we can only use the necesary pins in the ATMega, also you can put your programmer wherever you want.
### Schematic diagram
We connect all the 5V after StepDown together. Only use 1 diodo Schottky to the Micro.

![image](https://github.com/RoBorregos/RoboCup_RescueMaze_2020/blob/master/Files/Logic.PNG)
## Electronic components
 Material |Type
--------|------
Resistor|10k &#8486;, 220&#8486;, 100k &#8486;
ATMega|2560
Block T|
JST-XH|Male and Female
Lipo battery| 7.4V 1300mhA
Cable| Caliber 18 and 22
Orentation sensor| BNO055
Multiplexor I2C| TCA9548a
Temperature sensor| MLX90614
Ultrasonic sensor|  HC-SR04
Servomotor|MG905
Display LCD| 16x2
Module I2C| 16x2
Buttons| 
Limit Switches|
Step Down| LM2596
Motor controlator| L293D
Capacitors| 100nF
Crystal| 16 MHz
Diode| Schottky

## PCB Layout

PCB routed in EasyEDA

If you want to rout faster, download local router. We tried to let every component int he PCB near the real position of the sensor in the robot. Ont he other hand, we use 2 layer PCB, 1.6mm width.

![PCB](https://github.com/RoBorregos/RoboCup_RescueMaze_2020/blob/master/Files/PCB.PNG)
## Finished PCB
![PCB](https://github.com/RoBorregos/RoboCup_RescueMaze_2020/blob/master/Files/PCBFinished.jpeg)

## Additional modifications and improvements
We change the OpenMV ports, beocuse the were connected to a PWM and had to be in Analogic, so we connect whit one cable direct to the micro pin.

Use better your space, i didn't accomodate really well.
You may made a smaller PCB.

Let the MOSI,MISO and SCK pins whit one header, it makes easier to burn the bootloader if you have problems whit it.

## References/Support links
I follow this tutorial to made the Arduino Mega DIY (It's in spanish)

[DIY Arduino](https://www.prometec.net/arduino-en-protoboard/)