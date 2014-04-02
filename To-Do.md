solder in the toggle switch
solder in the toggle pin header
solder in 4.7khz pull up resistors
set the internal pull up for the toggle switch

relocate hall effect sensor
redo the magnets
velcro on the board
check the gyro to see if its working any better


##Software
- make the reset function interrupt driven. this will require 1 additional pin from the pro mini to the teensy. the pro mini will need additional code to send the reset signal. the teensy will need additional code (with an interrupt) to trigger the software reset
- incorporate start switch into the car for the competition (pin added to setup file, but not yet tested. the switch should now work as a toggle instead of just setting it to 1 location) see this explanation for the TOGGLE http://arduino.cc/en/Reference/Constants
- re-add "memory available" code
- test and debug each of the following areas of the code
  - gyroscope
  - [x] servo steering
  - [x] set waypoint by holding down ch3 for ~1 second
  - [x] import waypoints
  - [x] export waypoints
  - [x] switching from manual -> automatic -> waypoint set -> reset
  - [x] interrupt and hall effect sensor are working correctly and not missing any count
  - [x] serial line 1 is printing correctly
  - [x] serial bluetooth is echoing serial line 1
  - [x] verify that the RESET command functions that way we want it to
- confirm that each of the libraries is functioning correctly
- incorporate the laser line into the code (i.e. turn on, off, enabled by radio or by the android)
- incorporate vehicle speed (i.e. tire diameter) and how it affects distance traveled into the code
- reincorporate braking/deceleration into the system
- reincorporate cross track error
  - generate optimal splines for the car's path, possibly prior to starting the race
- modify servo.h or another header file to use a digital servo to increase steering update rate digital servo

----

- [x] I declare this finished. there's still more that could be done, but it's not necessary. also, the teensy arduino compiling works just fine with type "byte", etc.). clean up/remove/limit variable scope to individual files (mostly done, but more work can be done on this)
- [x] this this is also finished. it can too could be updated, but it's really not necessary. change all types to be better used (i.e. byte to int or even long)
- [x] develop code to monitor the radio status on the pro-mini (mostly complete, but more debugging can be done)
  - [x] I added in code for setting waypoints, but this needs to be debugged
- add a second serial line to the code that is for the bluetooth (added, but not yet debugged)
  - [x] it could/should mirror the hardwired serial out
- [x] debug manually setting of waypoints in the main code
- [x] fix menu system there were a few menus items that didn't function correctly (or were repeated). either way, just verify that all of the menu system works correctly. -> this seems to be functioning correctly on the teensy. i declare this issue closed unless it starts popping up again.
- [x] change the code to 0 out the accumulator to ensure that the angle is 0 at the start of the run
- [x] verify that the code runs correctly on the car (verify my multi-file modifications)
- [x] issue a pull request and merge the multi-file branch code into the main branch
- [x] create a new branch to start the migration to the teensy 3.1

##Hardware
- integrate the teensy pins for each function
  - laser line
  - pro mini to teensy reset
  - start toggle switch
- integrate teensy into car
- integrate laser line for the car
- attach the magnets and hall effect sensor in the appropriate locations
- integrate radio/MCU switch into car
- determine tire calibration and how to incorporate it into the calibration routines and menu system  
  - Have the car drive a straight path and then stop and determine the ratio of how much distance changes with speed  
  - Take photos of wheel with the go pro as the car is driving by
- fix losi bumper
- add a digital servo to car
- replace losi tires
- tune losi suspension system

----

- [x] incorporate new radio status monitoring system into the car
- [x] integrate bluetooth into the car
- [x] reprogram radio button 3 for additional switch positions. we are only going to be using the 3 position switche... manual -> automatic -> hold to set waypoint -> toggle quickly 3x over 1 sec to reset