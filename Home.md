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
```
