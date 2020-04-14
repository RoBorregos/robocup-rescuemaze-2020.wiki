## Overview
This area of the wiki was made to introduce the reader to the robot's main algorithm. The main purpose of this logic part of the code is the correct and efficient decision making of the robot. It is possible thanks to multiple classes that work together to achieve the prime movement pattern and most of the calculations that the robot makes related to positioning. 
 The algorithm is divided in classes, which are nested as in the following image (PhysicalFunctions is used also by the control part):

![alt text](https://github.com/RoBorregos/RoboCup_RescueMaze_2020/blob/Robot_Implementation/src/Images/Esquema_Clases.png "Classes diagram")

## Software
* Visual Studio code.
* Arduino IDE.

## Language
* C++.

## Classes
This is a list that includes the name a short description of each class:

* [Coord](https://github.com/RoBorregos/RoboCup_RescueMaze_2020/tree/Robot_Implementation/Libraries/Coord): Very short class. It just defines a structure that is used by other classes as a storage of two unsigned 8 bits integers (uint8_t) that together represent a coordinate, usually in a map.

* [Tile](https://github.com/RoBorregos/RoboCup_RescueMaze_2020/tree/Robot_Implementation/Libraries/Tile): Using bitwise operations, stores all the important characteristics of a tile. For example: if it has been visited, the position of the walls, if it is a black tile, a checkpoint or contains a bumper, etc.

* [TVector](https://github.com/RoBorregos/RoboCup_RescueMaze_2020/tree/Robot_Implementation/Libraries/TVector): Intended to recreate the C++ vectors in Arduino, but modified according to the necessities of the other segments of code. 

* [Ramp](https://github.com/RoBorregos/RoboCup_RescueMaze_2020/tree/Robot_Implementation/Libraries/Ramp): This class was not tested. It was meant to store two positions of the maze that symbolize the tiles that connects one ramp. The .ino file or the Map class would have a vector of ramps and it would be used to register and calculate paths.

* [Dijkstra](https://github.com/RoBorregos/RoboCup_RescueMaze_2020/tree/Robot_Implementation/Libraries/Dijkstra): Uses the Dijkstra algorithm and the class Map to estimate the shortest path to the next unvisited tile. It can be modified to calculate the shortest path to the initial position of the robot in the maze and the shortest path to the desired ramp when a floor was completed or when there was something that could cause the robot to change floor. 

* [Map](https://github.com/RoBorregos/RoboCup_RescueMaze_2020/tree/Robot_Implementation/Libraries/Map): This is one of the main classes. It includes the class TVector to create a 2-dimensional map composed by Tiles. This map is expandable, and it is intended to store the position of the robot in the maze. Contains functions to return the orientation of the robot, the number of rows and columns, add tiles, rows of tiles, and columns of tiles, etc.). The class would be better structured if used Coord.

* [PhyisicalFunctions](https://github.com/RoBorregos/RoboCup_RescueMaze_2020/tree/Robot_Implementation/Libraries/PhysicalFunctions): Works in conjunction with the control section of the code. Uses the class map to move the robot according to the desired path to follow. It also receives a map and update it according to what the robot detects.

* [VirtualFunctions](https://github.com/RoBorregos/RoboCup_RescueMaze_2020/tree/Robot_Implementation/Libraries/VirtualFunctions): Class used to test the logic of the algorithm and the decisions that the robot should make using a char map simulating a physical map without having to use the robot.

## Instalation Requirements
Just to have the Arduino IDE and preferably an Arduino MEGA to run the code.

## Aditional modifications and improvements
To implement a strategy to freely move on the different zones of the maze traveling through the shortest and most efficient path, using the calss Dijkstra to make those calculations. It would be good if the logic segment and the control  segment used the same function to move, detect walls, colors, orientation, etc. and update the map according to those measurements.

## References/Support links
[Dijkstra's Algorithm YouTube video](https://www.youtube.com/watch?v=GazC3A4OQTE&t=257s), by Computerphile

[RoBorrego's RoBorregos-Japon repository](https://github.com/tomvik/RoBorregos-Japon) (To complete the VirtualFunctions class)

[RoBorrego's Robocup2018 repository](https://github.com/AJahueyM/Robocup2018) (To create the TVector class)