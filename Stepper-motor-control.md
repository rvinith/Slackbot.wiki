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

so T/(a*r)*2.2lbs/kg=m
.016/(.2*.01)*2.2
# ### max is 17.6 lbs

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