# Installation

SSH/Putty to your Klipper and run the script
```
cd ~
git clone github.com/Shinobubu/Home_Nozzle.git
./Home_Nozzle/install.sh
```

# Uninstall
```
./Home_Nozzle/install.sh -u
```

# Printer.cfg
```
[home_nozzle]
endstop_pin: !PG14
position_feedrate: 200 
start_position: 320,0,50 # position of your Nozzle Endstop including the z starting point

pre_gcode:
; Add Gcode for your wipe or nozzle prep work here

post_gcode:
; Gcode to execute after Nozzle homing

[stepper_z]
position_endstop: 0 ; now that we're using the Nozzle as the endstop point position_endstop should be 0
```

# Setup
TODO: Yeah it's TODO.

For Beacon Users:
+ Always Bed scan at the nozzle temperature that you calibrated with.  ( for example 140c ) Since the thermal expansion of the nozzle will skew the scan results
+ It is recommended to design your printer with a nozzle cleaning system. And better if you have a way to polish the nozzle's tip like Bambu Lab X1C.


![IMG_6131](https://github.com/Shinobubu/Home_Nozzle/assets/14949931/ba101bb9-f9b5-4827-ac23-3cac8f219ba7)
(Bambu Style Nozzle wipe and polisher)

Pseudo PRINT_START Procedure:

+ Warm up nozzle for cleaning
+ Clean nozzle
+ Set Hot end to Bed leveling temperature (The temp used when using BEACON_CALIBRATION)
+ HOME_NOZZLE
+ Perform Auto Bed Leveling
+ Warm up nozzle to Printing Temperature
+ Wipe nozzle
+ HOME_NOZZLE  (We're now using the nozzle's offset at it's printing temperature)
+ Begin Printing the model.