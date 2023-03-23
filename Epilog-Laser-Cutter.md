The Epilog laser was in an absolutely terrible state when we obtained it. The machine is undergoing a complete rebuild and modification by Emery. Most of the parts for this machine are INCREDIBLY EXPENSIVE and no longer manufactured. **IF** they can be found, motors and the controller are several hundred dollars each. Thus, the plan is to gut the machine out and retrofit all motors to NEMA stepper motors, and drive the machine with open source CNC controllers and software.

The advantage the machine had in it's production state, is that it was a closed loop drive mechanism. Thus, it could operate much faster. Most low cost (such ad K40) laser cutters and 3D printers operate in open loop (that is, no feedback from the axis motion). It may require a bit of tuning, and we have to run the machine slower, but it is a much cheaper rebuild.

The main advantages this machine has over the K40 (once complete) are that it is a MUCH LARGER work area, the Z stage is much more level and flat, the laser is more powerful, and the laser tube is much more robust. While the K40 tube is a long, unprotected glass tube requiring water cooling, the Epilog tube is enveloped in a protective aluminum block, much smaller, and is air cooled.

## Condition
### The bad:
* X axis motor completely imploded (bearings toast, rotor wobbles freely in the housing)
* X and Y axis gummed up and grindy
* X axis optical encoder missing, optical tape worn down
* X axis endstop missing
* X axis mirrors fogged with soot
* Controller board toast. high power tracks burned from the INSIDE of the PCB
* Machine totally filthy and smelly

### The good:
* Main PSU is good
* Fans are in good shape
* Laser tube fires and is strong
* Aim laser and beam merge prism is good
* Mirrors cleaned up well
* Waffle and Z stage in good condition

## Rebuild
### Work done so far:
* Full cleaning
* X and Y axis cleaned and free.. still needs lubricant.. possible bearing replacements
* X axis motor mount redesigned and 3D printed, now mounted a NEMA stepper motor
* Y axis motor removed, plate added, now mounted a NEMA stepper motor

### To Do:
* Obtain a new controller board
* design mounts for End stop switches
* Power supply for new controller
* Wire and test X and Y axis to controller
* Adapt laser fire sequence to new controller GPIO and software (its a two step, two wire control)
* Z stage motor - adapt a NEMA stepper or servo driver
* rotator interface and rotator mechanism design (would be nice, but not essential to laser cutting)
* Put all of this project stuff on Github so others can follow in our footsteps of complete Epilog rebuilding