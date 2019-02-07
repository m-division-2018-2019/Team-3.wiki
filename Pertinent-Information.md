# The Actual Problem

The life of a blind in our society is very hard. Due to lack of vision, they are not able to do basic works like reading, writing, identification of objects, or moving around independently.
They always need someone to be around them to help. hence we need to substitute technology as a helper for these specially able people and make their life easier.

***

# Source of Information regarding the problem

The Information about the problems faced by the blind people can be gathered through the following sources:
* Local Schools For the Blind students.
* Research Institutions working with the blind students.
* doctors and subject experts
* NGOs working with the Blind.
* Information for internet
* WHO's yearly journal published about the specially abled people

***

# The Existing Solutions and Aids to Help the Blind people

* ## Braille scripts- to help the blind people read and write 
 	* braille generating printers
 	* braille press writing slates
 	* braille pin pressers

![](https://www.geocachingtoolbox.com/pages/codeTables/braille.png)
* ## Blinds sticks-to help the blind people walk in public places independently.
* ## Audio instructing Modules
***

# Explorable Areas to help the blind people

* Development of real time and accurate obstacle detecting systems.
* development of text to Braille converting machines.
* Hard copy text extractors
* path elevation detectors

***
## Obstacle Avoiding robots to help the Blind
Whenever a blind person needs to walk around n some public place he needs someone to guide him. In the sense someone to tell him about the obstacles ahead, elevations, potholes, stagnant water, stray animals, and many other such obstacles.
Hence here we can employ obstacle avoiding robots to help the blind in guiding them to move independently.


* An Obstacle Avoiding Robot is an Arduino based robot that uses Ultrasonic range finder sensors to avoid collisions.
* There are many types of mobile robot navigation techniques like path planning, self – localization and map interpreting. An Obstacle Avoiding Robot is a type of autonomous mobile robot that avoids collision with unexpected obstacles.

![](https://github.com/m-division-2018-2019/Team-3/blob/master/Obstacle-Avoiding-Robot-using-Arduino-Image-1-760x440.jpg)
## Circuit Diagram
![](https://www.electronicshub.org/wp-content/uploads/2015/12/Obstacle-Avoiding-Robot-using-Arduino-Circuit-1.jpg)

***
### Hardware Required
* Arduino Uno  
* Ultrasonic Range Finder Sensor – HC – SR04
* Motor Driver IC – L293D  
* Servo Motor (Tower Pro SG90)  
* Geared Motors x 2 
* Power Supply 
* Battery Connector
* Battery Holder
* Blind Stick
* Audio output
* Buzzer
## Component Description

|Component| Working|
|---------|--------|
| Arduino Uno ![](https://www.electronicshub.org/wp-content/uploads/2015/12/Arduino-Uno-Board.jpg)|Arduino Uno is an ATmega 328p Microcontroller based prototyping board.|
|HC – SR04![](https://www.electronicshub.org/wp-content/uploads/2015/12/Ultrasonic-Sensor.jpg)|It is an Ultrasonic Range Finder Sensor. It is a non-contact based distance measurement system|

***



## The Mechanism Behind its Working
When the robot is powered on, both the motors of the robot will run normally and the robot moves forward. During this time, the ultrasonic sensor continuously calculate the distance between the robot and the reflective surface.
This information is processed by the Arduino. If the distance between the robot and the obstacle is less than 15cm, the Robot stops and scans in left and right directions for new distance using Servo Motor and Ultrasonic Sensor. If the distance towards the left side is more than that of the right side, the robot will prepare for a left turn. But first, it backs up a little bit and then activates the Left Wheel Motor in reversed in direction. 
Similarly, if the right distance is more than that of the left distance, the Robot prepares right rotation.  This process continues forever and the robot keeps on moving without hitting any obstacle.!
[](https://cdn.instructables.com/FM1/DYW4/J5SFXVDW/FM1DYW4J5SFXVDW.MEDIUM.jpg)