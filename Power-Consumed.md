I have three outdoor garden helper devices.  
# The Question
How Much energy is consumed within a day?
# The Answer
## The Chomp Stomper
[The Chomp Stopper](https://github.com/BitKnitting/chomp_stopper/wiki) detects the movement of a rabbit and then sends a bark WAV through a mono speaker.  
<p align="center"><img src="https://docs.google.com/drawings/d/e/2PACX-1vQSl5irlDEVjao9IaGlCc_GTg-nH6AIht8w_EGb2SYRHk4d9lF-wokDe0HHOuxO-bp2wPCRTMXiNzW3/pub?w=555&amp;h=331" alt="text" ></p>   
Activities are more often referred to by engineers as the load on the circuit.
### Test Config
We'll be using an Itsy Bitsy connected through it's USB port. The USB cable has been modified to insert Adafruit's current sensor.

### Idle 
#### With All the Extras
The Itsy Bitsy is made up of many components.  
  
```
******************************************
Voltage: 4.98V | Current: 12.60 mA | Power: 0.06 W
```
#### Without the Extras
Things turned off:
* DotStar Micro LED (APA102-2020)
To turn off the DotStar, I set pins 40 and 41 to LOW.  This is because [Adafruit's itsy bitsy learning guide](https://learn.adafruit.com/introducing-itsy-bitsy-m0/pinouts#spi-flash-and-dotstar) said: "_The DotStar is connected to pin #40 (clock) and #41 (data) in Arduino..._"


 
Chips like the m0 used in the Itsy Bitsy have low power modes that can be turned on when the Itsy Bitsy is not doing anything.  This initial test ignores this.
##### Arduino script
```  
void setup() {
  // put your setup code here, to run once:

}

void loop() {
  // put your main code here, to run repeatedly:

}  


```

  
I'm thinking about using an 18650 battery as the power source.  The activities the Chomp Stomper does include:
* Doing nothing (the majority of the time).
* Detecting motion (around 3 - 10 times per day for about 2 seconds).
* Playing back a wav file (the same number of times motion is detected.  Playback for 5 seconds).  
# Energy Consumption 
Energy, power - what's the difference?  

An essential tool for this exploration is [Adafruit’s nifty INA219 Current Sensor Breakout](https://learn.adafruit.com/adafruit-ina219-current-sensor-breakout).  I "blinged" my breakout board out to detect current flowing through the USB's cable.  This way, I can measure everyone's energy needs.

To get a better feel, I'm evaluating how much energy I need for another one of my projects, 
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
