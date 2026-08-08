This page covers what a microcontroller is, the different development boards you'll encounter, open source licensing, and the detailed specs of the board used in this course: the **Adafruit Circuit Playground Express**.

## What is a Microcontroller

- Small computer on a single integrated circuit containing a processor core, memory, and programmable input/output peripherals.
- Microcontrollers are used in automatically controlled products and devices, such as automobile engine control systems, implantable medical devices, remote controls, office machines, appliances, power tools, toys and other embedded systems.

![Small microcontroller board example](images/img-002.png)

## Development Board

A development board is a printed circuit board built around a microcontroller (or larger processor) that exposes its pins so you can prototype circuits easily. Some common families:

![Microchip Pic](images/img-003.png)

Microchip Pic

![Propeller Parallax](images/img-004.png)

Propeller Parallax

![Arduino (ATMEL)](images/img-005.png)

Arduino (ATMEL)

![Beaglebone Arm](images/img-006.png)

Beaglebone Arm

![Raspberry Pi Arm](images/img-007.png)

Raspberry Pi Arm

![Adafruit Feather ATSAMD21 ARM Cortex M0 Processor](images/img-008.png)

Adafruit Feather ATSAMD21 ARM Cortex M0 Processor

## Licensing

#### Open Source - Software

Open source software is software that can be freely used, changed, and shared (in modified or unmodified form) by anyone. Open source software is made by many people, and distributed under licenses that comply with the Open Source Definition.

#### Open Source - Hardware

The CERN–OHL is to hardware what the General Public Licence (GPL) is to software. It defines the conditions under which a licensee will be able to use or modify the licensed material. The concept of 'open-source hardware' or 'open hardware' is not yet as well known or widespread as the free software or open-source software concept. However, it shares the same principles: anyone should be able to see the source (the design documentation in case of hardware), study it, modify it and share it.

## About [Adafruit Circuit Playground Express](https://www.adafruit.com/product/3333)

This is the board used throughout this course.

![Adafruit Circuit Playground Express](images/img-009.png)

![Adafruit Circuit Playground Express pinout](images/img-010.png)

ATSAMD21 ARM Cortex M0 Processor, running at 3.3V and 48MHz

- 10 x mini NeoPixels, each one can display any color
- 1 x Motion sensor (LIS3DH triple-axis accelerometer with tap detection, free-fall detection)
- 1 x Temperature sensor (thermistor)
- 1 x Light sensor (phototransistor). Can also act as a color sensor and pulse sensor.
- 1 x Sound sensor (MEMS microphone)
- 1 x Mini speaker with class D amplifier (7.5mm magnetic speaker/buzzer)
- 2 x Push buttons, labeled A and B
- 1 x Slide switch
- Infrared receiver and transmitter - can receive and transmit any remote control codes, as well as send messages between Circuit Playground Expresses. Can also act as a proximity sensor.
- 8 x alligator-clip friendly input/output pins
- Includes I2C, UART, 8 pins that can do analog inputs, multiple PWM output
- 7 pads can act as capacitive touch inputs and the 1 remaining is a true analog output
- Green "ON" LED so you know its powered
- Red board.D13 LED for basic blinking
- Reset button
- 2 MB of SPI Flash storage, used to store code and libraries.
- MicroUSB port for programming and debugging
- USB port can act like serial port, keyboard, mouse, joystick or MIDI!

## Related Pages

- [[Getting-Started]] - flash CircuitPython and set up your environment
- [[Electronics-Basics]] - components you'll wire up to this board
- [[Programming-Logic]] - the language used to program it
