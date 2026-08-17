This page covers electricity fundamentals and the components you'll wire up on a breadboard: switches, resistors, potentiometers, capacitors, LEDs, relays, and transistors.

## You Are In a Relationship!

Your computer and the microcontroller have a symbiotic relationship. The computer feeds the power (red) and ground (black). The blue wire is the data wire that communicates back and forth between the controller and the computer.

## Anode

- An anode is an electrode through which positive electric charge flows into a polarized electrical device.
- Anode current flows into the device.
- Anode is usually the positive pole (+).

## Cathode

- A cathode is the electrode from which a conventional current leaves a polarized electrical device.
- Cathode current departs.
- Cathode is usually the negative pole (-).

### Electricity will always follow the path of least resistance

![Path of least resistance](images/img-018.gif)

Watts = Volts * Amps

**Water Analogy**

- Volts - Size of the pipe
- Amps - How much water

**AC vs DC**

- Alternating Current: the flow of electric charge periodically reverses direction.
- Direct Current: the flow of electric charge is only in one direction.

## Switches

Switches are physical inputs that allow a user to push or pull a piece that connects or disconnects metal plates to allow electric current to flow through a circuit.

![Switch types](images/img-020.png)

![Switch types detail](images/img-021.png)

[Types of Switches - Electronics Basics](https://www.thegeekpub.com/245859/types-of-switches-electronics-basics/)

## Resistor

- Resistors act to reduce current flow, and, at the same time, act to lower voltage levels within circuits.
- Measured in Ohms.

![Resistor](images/img-022.jpg) ![Resistor](images/img-023.png)

### Resistor Types

![Resistor types](images/img-024.jpg) ![Resistor types](images/img-025.jpg) ![Resistor types](images/img-026.jpg) ![Resistor types](images/img-027.jpg) ![Resistor types](images/img-028.jpg)

### Potentiometer - Pot

- Rotary Variable Resistor

![Potentiometer](images/img-029.jpg) ![Potentiometer](images/img-030.jpg) ![Potentiometer](images/img-031.jpg)

### Thermistor

A thermistor is a type of resistor whose resistance varies significantly with temperature.

![Thermistor](images/img-032.jpg)

### Photoresistor

A light-controlled variable resistor.

![Photoresistor](images/img-033.jpg)

## Capacitor

- Used to store energy.
- Measured in farads.
- Common types are: Ceramic or Electrolytic.
- Electrolytic capacitors have polarity (+ long leg and - short leg).
- Ceramic capacitors have no polarity.

![Capacitor](images/img-034.jpg) ![Capacitor](images/img-035.png)

## LED - Light Emitting Diode

- Two-lead semiconductor light source.
- Has polarity.
- Long leg: Anode (Positive +).
- Short leg: Cathode (Negative -).

![LED](images/img-036.png) ![LED polarity](images/img-037.jpg)

## Relay

- Electrically operated switch.
- Many relays use an electromagnet to mechanically operate a switch.
- Relays are used where it is necessary to control a circuit by a low-power signal (with complete electrical isolation between control and controlled circuits), or where several circuits must be controlled by one signal.

![Relay](images/img-038.jpg)

## Transistor

- Semiconductor device used to amplify and switch electronic signals and electrical power.
- 2 main types: NPN and PNP.
  - NPN: Add a positive charge to make a connection between 2 negative signals.
  - PNP: Add a negative charge to make a connection between 2 positive signals.

![Transistor](images/img-039.jpg) ![Transistor](images/img-040.jpg)

## Breadboard

A breadboard lets you prototype circuits without soldering, by pushing component legs and jumper wires into a grid of spring-loaded connectors.

### Basic Setup

![Breadboard basic setup](images/img-049.png)

## Related Pages

- [[Motors]] - DC, servo, and stepper motors
- [[Input-Scripts]] - wiring these components to code (digital/analog IO, PWM)
- [[Signals-Protocols]] - how microcontrollers communicate with other devices
