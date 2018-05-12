
# Introduction 
Does it bother you to pull a heavy suitcase when you are traveling long distances? Have you ever wanted the suitcase to follow you instead of pulling or pushing it? This project will liberate your hands and solve your long-distance travel problems.

# Purpose 
The project is aimed to design a prototype of self-propelled suitcase. The suitcase should be able to follow the user without pushing. The main components including two Arduino UNO boards, two Xbee-XB24C wireless modules, two Xbee explorer regulated shields, two HC-SR04 ultrasonic chips, Xbee USB adapters, two TIP 120 transistor and four motors. 

# Function
Ultrasonic chip will send a wave to the object that in front of the prototype and receive a reflection from the object. Through the time difference, the distance between the prototype and the object can be calculated. When the distance is bigger than the threshold in the code, motor will be activated to achieve the effect of following. 

# How does it work 
## HC-SR04 ultrasonic chip
The role of this chip is to calculate the distance between the chip and the measured object by calculating the interval between sending and receiving ultrasonic waves. During the midterm project, I found the one disadvantage of this chip is that there are several numbers in a set of data that are not very accurate. This will lead to the measurement of the distance is not always accurate. In this project, I use two ultrasonic chips to reduce uncertainty. When the data they measure are close, the average value of the measured data will be used as a condition judgment by the program. When the difference between the measured data is large, the smaller data is read as the condition of the judgment.

![](https://github.com/RH11180/ECE387-FINAL/blob/master/2ultrasonic.jpg)
Figure1 :The image of two ultrasonic on the prototype. 

## Xbee
### shield for Xbee
The shield for Xbee is Sparkfun XBee Explorer Regulated which has four pins on it, VCC, ground, digital in and digital out. 
![](https://github.com/RH11180/ECE387-midterm/blob/master/xbee%26explorer.jpg)
Figure2 :shield with Xbee on it
### USB Adapter
Xbee chip was connect to the computer using Xbee USB adapter 
![](https://github.com/RH11180/ECE387-FINAL/blob/master/usb%20adapter.jpg)
Figure3 : USB adapter
### Xbee wireless setting
Using XCTU change the setting of both sender and receiver of the Xbee. They have to be in same channel and Pan ID. 
To let them actually talk to each other, you need to set the destination address high and low of one Xbee chip to the serial number high and low of the other Xbee chip. The source address of each Xbee chip should be unique. The receiver’s source address should be match the address on sender’s code. 
![](https://github.com/RH11180/ECE387-FINAL/blob/master/sender%201.png)
Figure4 :sender setting
![](https://github.com/RH11180/ECE387-FINAL/blob/master/receiver%201.png)
Figure5 :receiver setting

The CE of sender is coordinator and the CE of receiver is end device. They also have same interface data rate and both chips must be in API 2 mode.  
![](https://github.com/RH11180/ECE387-FINAL/blob/master/receiver%20and%20sender%202.png)
Figure6 :The second setting of sender and receiver should be the same 
## The diagrams
### Sender
![](https://github.com/RH11180/ECE387-FINAL/blob/master/rssisender.png)
Figure7 :diagram of sender
### Receiver
![](https://github.com/RH11180/ECE387-FINAL/blob/master/rssireceiver.png)
Figure8 :diagram of receiver
## Real connection
### Sender
![](https://github.com/RH11180/ECE387-FINAL/blob/master/sender.jpg)
Figure9 :actual picture of sender
### Receiver
![](https://github.com/RH11180/ECE387-FINAL/blob/master/prototype.jpg)
![](https://github.com/RH11180/ECE387-FINAL/blob/master/prototype%202.jpg)
Figure10&11 :actual picture of receiver
# Code
[Sender](https://github.com/RH11180/ECE387-FINAL/blob/master/rssisender.ino)

[Receiver](https://github.com/RH11180/ECE387-FINAL/blob/master/rssireceviver.ino)
# Demo
https://youtu.be/z_j-UyJJMsM
# Problems
## Solved Problems
The current supply of the Arduino board is too low to drive motor, so using the TIP 120 (NPN) transistor which allow separated power supply for the motor. Arduino just control the transistor. 
![](https://github.com/RH11180/ECE387-FINAL/blob/master/tip120.png)
Figure 12: TIP 120

The ultrasonic chip sometimes gives abnormal numbers. Using the two ultrasonic chips to eliminate the error cause by the chip itself.

## Problems still exist
Although the four wheels are driven by four motors but speed of four wheel are nuances. I think is because of the torque of four motors is not fully distributed, especially when some weight was added on the prototype or running on rough terrain. 
The signal strength of the Xbee varies on different environment. And whether there are objects blocking two Xbee modules.

# Possible future modifications
Replace the current motors by more accurate motors, such as those used on drones. 
Adding GPS module to track the location of the suitcase. 

# Conclusion
The idea of self-propelled luggage was basically accomplished, but more questions were generated in the process of completing the idea. 
# Reference
Xbee-Arduino Guide :https://github.com/andrewrapp/xbee-arduino/wiki/Developers-Guide

Xbee Library:https://github.com/andrewrapp/xbee-arduino

