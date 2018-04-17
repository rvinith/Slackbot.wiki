correct stepper
https://www.openimpulse.com/blog/products-page/product-category/42byghm809-stepper-motor-1-68-4-2-kg%E2%8B%85cm/


l298n_dual_motor_controller_module.pdf
http://www.tigoe.com/pcomp/code/circuits/motors/stepper-motors/
https://www.arduino.cc/en/Reference/StepperConstructor

--be careful with the .step function--b/c it pauses the rest of the code until the motor is done moving--will that be ok?

Ummm I don't think stepper motors will be able to pull much weight:
https://www.robotshop.com/blog/en/drive-motor-sizing-tool-9698
T=F*R, T=m*a*r; m is mass, a is acceleration, r is the radius of the wheel
for 20 lbs that's
=9.07*.2*.01=.01814 NM
try T= I*alpha
use I = 1/2MR^2 and a=alhpa*r alpha=a/r
tau=1/2MRa
2tau/(R*a)=M

NEW# 
new idea:
2tau/(R*a)*2.2lbs/kg=weight
2*.412/(.05*.6)*2.2= 60 lbs

old idea T/(a*r)*2.2lbs/kg= weight
0.4118793/(.4*.0508)=44 lbs

Step accuracy: ±5%
Ambient temperature range: 20°C ~ 50°C
Insulation resistance: 100MΩ Min.50V DC
Dielectric strength: 500V AC for 1 minute
Step angle: 0.9°
400 steps / rev
Voltage rating: 2.7 V
Current rating: 1.68 A
Resistance: 1.6 Ω per coil
Inductance: 3.5 mH per coil
Temperature rise tolerance: 80°C
Holding torque: 4200 g⋅cm =0.4118793 NM
Detent torque: 260 g⋅cm
Number of leads: 4
Motor length : 4.8 cm
Nema 17 form factor
Weight:  340 g

OLDDDDDDD!# 
so T/(a*r)*2.2lbs/kg=m
.016/(.2*.01)*2.2
max is 17.6 lbs

our specs:
Step Angle (degrees) :1.8
2 Phase
Rated Voltage : 12V
Rated Current : 0.33A
Holding Torque : 2.3kg*cm
5mm Diameter Drive Shaft
Winding resistance: 32.6 Ω
Winding inductance: 48 mH
Max flux linkage: 1.8 Vs
Maximum Detent Torque: 0.016 N.M
Total inertia (kg.m.m): 3.5 Kg.m.m
Total friction (kg.m/s): 4 Kg.m/s
NEMA 17 Mounting Hole Pattern (31mm)
Motor Width: 42mm (1.67”)