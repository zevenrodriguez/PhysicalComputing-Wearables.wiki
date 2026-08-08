Reference for the three motor types you'll encounter in physical computing projects: DC, Servo, and Stepper.

## DC Motor

![DC motor](images/img-042.jpg)

The magnetic field in a brush DC motor is produced by current sent through a commutator and brush that are connected to the rotor. Brushes are made of carbon and can be separately excited or self excited. The stator is the enclosure that contains the components of the motor and contains the magnetic field. The commutator is an electrical switch that reverses the current between the rotor and the external power source. It is a method of applying electrical current to the windings and produces a steady rotating torque by reversing the current direction.

![DC motor diagram](images/img-043.jpg)

[DC Motors - IQS Directory](https://www.iqsdirectory.com/articles/electric-motor/dc-motors.html)

## Servo Motor

- [Servo Example](https://drive.google.com/file/d/110CJgYk_xsDYr3auXFtPGWQpiCgg51rw/view?usp=sharing)
- [Servo Video](https://drive.google.com/file/d/1usLQVNHOR3cU_vnkwznEu1pKssMBvfHc/view?usp=sharing)
- [Servo Motor Hub](https://cad.onshape.com/documents/fd99423fbaec0f6ff723ce5a/w/6f2b9c9adbb45c649a635741/e/a3084179eff001586f354e22) - Note: this part fits really tight, working on an updated version
- [Servo Motors - Adafruit Documentation](https://learn.adafruit.com/adafruit-circuit-playground-express/circuitpython-servo)
  - [Standard Servo Code](https://learn.adafruit.com/using-servos-with-circuitpython/high-level-servo-control#standard-servo-3067160)
  - [Continuous Servo Code](https://learn.adafruit.com/using-servos-with-circuitpython/high-level-servo-control#continuous-servo-3028359)

![Servo motor](images/img-044.jpg)

![Servo motor mechanism](images/img-045.png)

It consists of a DC motor, gear assembly, and feedback control circuitry. A PWM signal is used to control the servo motor and is applied on the control signal pin.

The servo's feedback control circuitry contains a comparator which compares the control signal (PWM) and the potentiometer reference signal to generate an error signal, which is later amplified and given to the DC motor.

The DC motor shaft is connected to the potentiometer shaft (knob) through the gear assembly. So rotating the DC motor rotates the potentiometer, which in turn changes the potentiometer reference signal given to the comparator.

[Servo Motor - Electronic Wings](https://www.electronicwings.com/sensors-modules/servo-motor)

## Stepper Motor

![Stepper motor](images/img-046.png)

When we energize or let current flow through the coils, particular magnetic fields are generated in the stator that either attract or repel the rotor. By activating the coils step by step, one after another in a particular order, we can achieve continuous motion of the rotor - and we can also make it stop at any position.

[Stepper Motors and Arduino - How To Mechatronics](https://howtomechatronics.com/tutorials/arduino/stepper-motors-and-arduino-the-ultimate-guide/)

## Related Pages

- [[Electronics-Basics]] - electricity fundamentals and components
- [[Input-Scripts]] - PWM signals used to drive servos
