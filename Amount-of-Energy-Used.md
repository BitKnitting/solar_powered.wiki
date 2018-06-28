I don't have a great feel on how "big" a solar cell I need for my outdoor projects.  Do I need a solar cell that is more voltage than what I am trying to charge, but is there a "best" voltage size?  Is there a "best" power size?  

To get a better feel, I'm evaluating how much energy I need for another one of my projects, [the Chomp Stopper](https://github.com/BitKnitting/chomp_stopper/wiki).  This little beauty detects the movement of a rabbit and then sends a bark WAV through a mono speaker.  
# Amount of Energy Used
The different energy use states I see the Chomp Stopper being in include:
* detecting motion.
* playing the WAV file.
* sitting around.
## Test Setup
To figure out the amount of energy used, I need to measure how much current is drawn.  An essential tool for this exploration is [Adafruit’s nifty INA219 Current Sensor Breakout](https://learn.adafruit.com/adafruit-ina219-current-sensor-breakout).
### Power Needed to Run The Motion Detector
```
Bus voltage: 4.152 V
Shunt voltage: 0.00019 mV
Current: 1.9 mA

Bus voltage: 4.156 V
Shunt voltage: 0.0002 mV
Current: 2.0 mA

Bus voltage: 4.156 V
Shunt voltage: 0.00019 mV
Current: 2.2 mA
```
P = I*V = .002 * 4.156 = .008312W
