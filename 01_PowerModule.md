
<img src="https://github.com/TrapaCivet/SpaceShipSimulator/blob/master/HardwareFiles/01_PowerModule.01.png" width="400">

#Power control module

##Concept
The concept of this module is that it will be the master power distrubution control. The switches on this module turn on and off power sources (Solar, Battery, Reactor, Shore power) and power destinations and systems. (Engines, Docking systems, life support etc.).

##Wiring
Simple array of switches, and a simple array of RGB Led's

##Serial Command List
-  :STS:  This command will return a list of the on-off state of every switch
-  :bk0:##  This command will set the blink state to 0 (no blink status, reflect on-off of switch) for whatever switch identified by ##
-  :bk1:##  This command will set the blink state to 1 (always off) for whatever switch identified by ##
-  :bk2:##  This command will set the blink state to 2 (Yellow rapid blink) for whatever switch identified by ##
-  :bk3:##  This command will set the blink state to 3 (Yellow rapid blink) for whatever switch identified by ##
-  :bk4:##  This command will set the blink state to 4 (Red steady blink) for whatever switch identified by ##

##Code
[[Source code]]

