Welcome to the SuperTX wiki!



**General Pricipals.**

Generating PPM
Almost all tx modules are just transmitters with PPM input (Channels doesn't matter if we serve PPM for 6 channel they work as 6 channel tx and serving 8 channels PPM make the same tx as 8 channel tx), that ppm can be served by arduino using PWM Pin(just one pin is enough), And the PPM generation function works  indipendantly working using timer(so that will not effect work load or other delay in loop) and reads values from array PPM[],


Reading Stick values
Is simples business if you used arduino, we all know that the sticks are working using potentiometers,so this readings are taking using analogread method using analog pins gives resolution of 1024 stages, and this values stores in Sickval[] array( some calibration procedures are doing while storing using map() function here to get the exact end points 1000 to 2000).
The connections are left pin from potentiometer to Ground, Center to analog pin of arduino, right pin to 5v rail of arduino.


Switches
Are functioning using arduino digital pins with enabled internal pullup, will give "HIGH" if the pin not connected(switch off) and "LOW" if the pin connected to ground(Switch is on)


Trims
Broke analog trims and added tactile switches inside and Working just like other switches, 


Assinning Stick to channels using menu
Is actually linking arrays Stickval[] to corresponding PPM[] Depends on the settings/mix.


OLED Display
Driving with u8glib






**Pin Assignments.**
SWAPin A14
SWBPin A15

LEDG 45
LEDR 44

BATT A0 // Please dont try to connect directly to battery, Need Voltage Divider To Connect Battery.

//Analog pins without Prefix "A"
Ail 8
Ele 9
Thr 10
Rud 11
VRA 12
VRB 13

// Push Switches For Menu/additional operations
PUSHSW1  32
PUSHSW2  33

//PPM Output Pin to TX Module
PPMPin 2

// Digital Pins Trim Switches
EleTR0  5
EleTR1  6
AilTR0  7
AilTR1  8
ThrTR0  9
ThrTR1  10
RudTR0  11
RudTR1  12