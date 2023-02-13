# MOTOR SIZING


Rack:

Mass of body(m) = 0.25 Kg

Length=23cm

Acceleration due to gravity(g) = 9.8 m/s^2

μ = 0.45

F = m * g

F = 0.25 * 9.8

F = 2.45 N

Now considering friction

f = mg * μ

f = 2.45 * 0.45

f =1.1025 N

Now Torque : T = f * (D/2)

T = 1.1025 * (0.075/2)

T = 0.04134 Kg-m

T = 0.04134 * (100/9.8)

T = 0.4218 Kg-cm

Pinion:

Mass of body(m) = 0.153 Kg

Diameter=0.4cm

Acceleration due to gravity(g) = 9.8 m/s^2

μ = 0.45

F = m * g

F = 0.153 * 9.8

F = 1.4994 N

Now considering friction

f = mg * μ

f = 1.4994 * 0.45

f =0.6747N

Now Torque : T = f * (D/2)

T = 0.6747 * (0.075/2)

T = 0.02530 Kg-m

T = 0.02530 * (100/9.8)

T = 0.2581 Kg-cm



Considering Factor Of safety i.e. FOS = 1.3

Final Torque = T * FOS

Final Torque = 0.241 * 1.3

∴ Final Torque = 0.31 Kg-cm @ 12V

∴ By comparing with table of specification for 0.241 Kg-cm Rated Torque , We need Stepper Motor.

# BATTERY SIZING
|SL.NO|COMPONENT|QUANTITY|LOAD CAPACITY|
|-----|---------|--------|-------------|
|01|STEPPER MOTOR|01|500|
|02|AURDINO MEGA|01|40|
  

TOTAL CURRENT = CURRENT OF STEPPER MOTOR+AUDINO BOARD
              =    500                   +40
TOTAL CURRENT =      540
MULTIPLY BY SAFETY FACTOR =540*1.2
                           = 648

TOTAL CURRENT =648 mA