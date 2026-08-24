Smart Locker Weight Monitoring & Theft Detection System
Project Overview
The Smart Locker Weight Monitoring & Theft Detection System is an Arduino-based embedded system designed to monitor the weight of items stored inside a locker.
The system detects abnormal changes in weight and activates an alert when a significant change is detected, helping identify possible unauthorized removal of stored items.
Objectives
 Monitor the weight of objects inside a locker.
 Detect abnormal weight changes.
 Provide an alert when an unauthorized weight change is detected.
 Demonstrate sensor interfacing and embedded-system development.
Components Used
 Arduino Uno
 10 kg Load Cell
 HX711 Load Cell Amplifier
 Buzzer
 Connecting Wires
 Breadboard
 Power Supply
Working Principle
The load cell detects changes in the force/weight placed on the locker platform.
The small electrical signal from the load cell is amplified and digitized by the HX711 module.
The Arduino reads the weight data from the HX711 and continuously monitors changes in the measured weight.
If the weight changes beyond the defined threshold, the Arduino activates the buzzer to indicate a possible unauthorized removal of an item.
System Flow
Load Cell → HX711 → Arduino → Weight Monitoring → Threshold Detection → Buzzer Alert
Technologies Used
 Arduino
 Embedded C/C++
 HX711
 Load Cell
 Sensor Interfacing
 Embedded Systems
HX711 Connections
HX711
Arduino
VCC
5V
GND
GND
DOUT
Digital Pin 3
SCK/CLK
Digital Pin 2
Buzzer: Digital Pin 4
Future Improvements
 ESP32-based wireless monitoring
 Mobile notification when theft is detected
 Cloud-based weight monitoring
 Improved noise filtering and calibration
 Data logging and visualization
Author
Nishka G M 
Electronics & Instrumentation Engineering 
JSS Academy of Technical Education, Bengaluru
