I don't have a great feel on how "big" a solar cell I need for my outdoor projects.  Do I need a solar cell that is more voltage than what I am trying to charge, but is there a "best" voltage size?  Is there a "best" power size?  

To get a better feel, I'm evaluating how much energy I need for another one of my projects, [the Chomp Stopper](https://github.com/BitKnitting/chomp_stopper/wiki).  This little beauty detects the movement of a rabbit and then sends a bark WAV through a mono speaker.  
# Amount of Energy Used
The different energy use states I see the Chomp Stopper being in include:
* detecting motion.
* playing the WAV file.
* sitting around.
## Test Setup
To figure out the amount of energy used, I need to measure how much current is drawn.  An essential tool for this exploration is [Adafruit’s nifty INA219 Current Sensor Breakout](https://learn.adafruit.com/adafruit-ina219-current-sensor-breakout).
## Power used by Itsy Bitsy
with  
```
dot = adafruit_dotstar.DotStar(board.APA102_SCK, board.APA102_MOSI, 1, brightness=0.5)

***

dot[0] = 0,0,0
Current ~ 9mA
Load Voltage = 5V
Power used = .009*5 = .045W
***
dot[0]=255,255,255
Bus Voltage:   5.00 V
Shunt Voltage: 0.92 mV
Load Voltage:  5.00 V
Current:       20.10 mA

Bus Voltage:   5.00 V
Shunt Voltage: 0.91 mV
Load Voltage:  5.00 V
Current:       35.00 mA

Bus Voltage:   4.98 V
Shunt Voltage: 0.91 mV
Load Voltage:  4.98 V
Current:       30.20 mA

Bus Voltage:   4.93 V
Shunt Voltage: 0.91 mV
Load Voltage:  4.93 V
Current:       9.60 mA

Bus Voltage:   4.95 V
Shunt Voltage: 1.94 mV
Load Voltage:  4.95 V
Current:       9.00 mA

Bus Voltage:   5.00 V
Shunt Voltage: 3.48 mV
Load Voltage:  5.00 V
Current:       8.70 mA

Bus Voltage:   5.00 V
Shunt Voltage: 1.52 mV
Load Voltage:  5.00 V
Current:       8.70 mA

Bus Voltage:   4.94 V
Shunt Voltage: 1.35 mV
Load Voltage:  4.94 V
Current:       9.10 mA

Bus Voltage:   5.00 V
Shunt Voltage: 3.50 mV
Load Voltage:  5.00 V
Current:       34.20 mA

Bus Voltage:   5.00 V
Shunt Voltage: 1.62 mV
Load Voltage:  5.00 V
Current:       24.40 mA
```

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
