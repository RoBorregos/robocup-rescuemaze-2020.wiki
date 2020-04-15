## Overview
Control System programmer was to ensure the precise movement and correct performance of the sensors behind the robot. The main objective is has a perfect robot movement to get a a great performance in the competition.

## Software
* Arduino Software(IDE).
* Visual Studio Code.

## Language
* C++.

## Code Graphic
![alt text](https://github.com/RoBorregos/RoboCup_RescueMaze_2020/blob/Robot_Implementation/src/Images/code_graphic.png "Classes diagram")

## BNO
[BNO](https://github.com/RoBorregos/RoboCup_RescueMaze_2020/tree/Control/Libraries/BNO) class has all the functions to get the robot angle and his calibration. To have a good use of the BNO, you need to calibrate it before you use it. 

## Common
[Common](https://github.com/RoBorregos/RoboCup_RescueMaze_2020/tree/Control/Libraries/Common) file was implemented to use all the variables that you can use in all the files.

## Control
[Control](https://github.com/RoBorregos/RoboCup_RescueMaze_2020/tree/Control/Libraries/Control) class has all the functions to get all the correct values of the sensors to move the robot in the desired direction. This class is so necessary to move the robot in the desired position.

## DropKit
[DropKit](https://github.com/RoBorregos/RoboCup_RescueMaze_2020/tree/Control/Libraries/DropKit) class was implemented to drop kit whit a servo if the robot detect a victim on whole map.

## Motors
[Motors](https://github.com/RoBorregos/RoboCup_RescueMaze_2020/tree/Control/Libraries/Motors) class was implemented to move the robot in any direction.

## Movement
[Movement](https://github.com/RoBorregos/RoboCup_RescueMaze_2020/tree/Control/Libraries/Movement) class is the most important, it has all classes inside this one. It is worked with PID algorithms, His main function is to move the robot perfectly, while the robot is turn or advance, it is able to detect victim in any moment. When the robot is advance or pass ramp, it is able to go straight.

## Multiplexor
[Multiplexor](https://github.com/RoBorregos/RoboCup_RescueMaze_2020/tree/Control/Libraries/Multiplexor) class was implemented to use some sensors with I2C, this sensor ignores I2C errors and allows better functionality.
To know how to use multiplexor in code, go to visit this web page [Multiplexor tcaselect](https://learn.adafruit.com/adafruit-tca9548a-1-to-8-i2c-multiplexer-breakout/wiring-and-test)

## Screen
[Screen](https://github.com/RoBorregos/RoboCup_RescueMaze_2020/tree/Control/Libraries/Screen) class was implemented to use the Liquid Crystal Display, has all the functions to print on the screen in any way.

## SensorMap
[SensorMap](https://github.com/RoBorregos/RoboCup_RescueMaze_2020/tree/Control/Libraries/SensorMap) class has all the functions to detect targets on the map, there are functions to detect the tile color, detect heat victims, and detect if there are walls around the robot with the ultrasonic sensors.
To know how to give each direction to MLX90614 sensor and detect heat victims, go to this web page [MLX90614](https://ofimatica-programacion.blogspot.com/2017/05/arduino-mega-leer-dos-sensores-mlx90614.html)