##Software
- change all types to be better used (i.e. byte to int or even long)
- clean up/remove/limit variable scope to individual files (mostly done, but more work can be done on this)
- confirm that each of the libraries is functioning correctly
- re-add "memory available" code
- develop code to monitor the radio status on the pro-mini (mostly complete, but more debugging can be done)
  - i added in code for setting waypoints, but this needs to be debugged
- debug manually setting of waypoints in the main code
- add a second serial line to the code that is for the bluetooth (added, but not yet debugged)
  - it could/should mirror the hardwired serial out
- incorporate start switch into the car for the competition (pin added to setup file, but not yet tested. the switch should now work as a toggle instead of just setting it to 1 location)
- incorporate the laser line into the code (i.e. turn on, off, enabled by radio or by the android)
- incorporate vehicle speed (i.e. tire diameter) and how it affects distance traveled into the code
- reincorporate cross track error
  - generate optimal splines for the car's path, possibly prior to starting the race
- fix menu system
  - there were a few menus items that didn't function correctly (or were repeated). either way, just verify that all of the menu system works correctly
- reincorporate braking/deceleration into the system
- modify servo.h or another header file to use a digital servo to increase steering update rate digital servo
<br><br>
- [x] change the code to 0 out the accumulator to ensure that the angle is 0 at the start of the run
- [x] verify that the code runs correctly on the car (verify my multi-file modifications)
- [x] issue a pull request and merge the multi-file branch code into the main branch
- [x] create a new branch to start the migration to the teensy 3.1


##Hardware
- map out the teensy pins for each function (remaining pin is for the laser line)
- attach the magnets and hall effect sensor in the appropriate locations
- integrate teensy into car
- incorporate new radio status monitoring system into the car
- reprogram radio button 3 for additional switch positions
- incorporate start switch into the car for the competition
- integrate laser line for the car
- integrate radio/mcu switch into car
- determine tire calibration and how to incorporate it into the calibration routines and menu system  
  - Have the car drive a straight path and then stop and determine the ratio of how much distance changes with speed  
  - Take photos of wheel with the go pro as the car is driving by
- fix losi bumper
- add a digital servo to car
- replace losi tires
- tune losi suspension system
- [x] integrate bluetooth into the car
