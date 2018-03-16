Welcome to the ECE-387-Midterm-Arduino-IR-Car wiki!

**# My Chip**
I used the HC-05 bluetooth module!
It communicates through serial communication.

**# Pin Out for HC-05:**
**VCC** - Connects to a 3.3V source
**GND** - Connects to ground
**STATE** - Changes state between slave and master
**EN** - Enables the module if high, else the module is off
**Rx** - Receives signal
**Tx** - Transmits signal

**# Setup**
I used the UCTRONICS Robot Car kit to build a car with two DC motors with wheels and a castor wheel in the back.
The motors were controlled by a motor shield that fit on top of an Arduino connected to a four AA battery pack for power. 
The HC-05 module fit into the motor shield connecting its pins as follows:
Tx from module to Rx of Arduino, Rx from chip to Tx of Arduino.
The motor shield also had an IR sensor on it.  

**# **