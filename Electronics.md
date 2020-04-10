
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
Image of schematic module

![image](files/Users/diego/Downloads/lmao.jpeg)

[![N|Solid](https://cldup.com/dTxpPi9lDf.thumb.png)](https://nodesource.com/products/nsolid)

## [Logic/programming module] module
Small description of what the module does, power specifications, etc.
### Schematic diagram
Image of schematic module
[![N|Solid](https://cldup.com/dTxpPi9lDf.thumb.png)](https://nodesource.com/products/nsolid)
## Electronic components
 Material |Type
--------|------
Resistor|10k &#8486;, 220&#8486;, 100k &#8486;
ATMega|2560
Arduino| Mega 2560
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

## PCB Layout
Image of PCB layout
[![N|Solid](https://cldup.com/dTxpPi9lDf.thumb.png)](https://nodesource.com/products/nsolid)
## Finished PCB
Image of PCB
[![N|Solid](https://cldup.com/dTxpPi9lDf.thumb.png)](https://nodesource.com/products/nsolid)
## Additional modifications and improvements
Additional modifications when assembling or that were not planned in the PCB design/improvements.
## References/Support links
Tutorials you followed, links to git