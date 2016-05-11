## Send CMD to Lidar Rig ##
* The lidar rig can recive commands in form of rotation direction and preprogrammed commands for fixed rotational magnitude's. *

* Sending the char 'v' will program the rig to turn Clockwise.
* Sending the char 'c' will program the rig to turn Counter Clockwise.
* Sending the char '1' will result in the rig turning 90 degrees, 1 degree at a time, returning an angle value and range value per degree. 
* Sending the char '2' will result in the rig turning 180 degrees, 1 degree at a time, returning an angle value and range value per degree. 
* Sending the char '3' will result in the rig turning 360 degrees, 1 degree at a time, returning an angle value and range value per degree. 
* Sending the char '4' will result in the rig turning 5 degrees, 1 degree at a time, returning an angle value and range value per degree. 
* Sending the char '5' will result in the rig turning 10 degrees, 1 degree at a time, returning an angle value and range value per degree. 

## Lidar Return Data ##

* First byte is 0x4C 'L' Confirming lidar data.
* Second byte is 0x41 'A' Confirming comming data is Angle Value.
* byte 3 and 4 is the Angle value represented as a 16bit Unsigned Integer.
* Byte Five is 0x52 'R' Confirming comming data is Range Value.
* Byte 6  and 7 is the Range value represented as 16 bit Unsigned Integer.
* Byte Eight is 0x0d Representing CR.
* Byte Nine is 0x0a Representing LF.
* Byte Ten is 0x04 Representing End of transmission.

* In the event of completed rotational CMD the Lidar Rig will send 0x51 'Q' representing end of CMD and completed readings.