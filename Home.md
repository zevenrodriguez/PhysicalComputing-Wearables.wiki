# Welcome to the Physical Computing & Wearables Wiki

Physical Computing means building interactive physical systems by the use of software and hardware that can sense and respond to the analog world.

![Interactive System](images/img-001.png)

---

## 📚 Quick Navigation

### Electronics & Programming
- [[Getting-Started]] – Flash your board and set up your environment
- [[Hardware-Overview]] – Specs of the Circuit Playground Express
- [[Electronics-Basics]] – Electricity 101 and component glossary
- [[Programming-Logic]] – Understanding CircuitPython and code structures
- [[Input-Scripts]] – Using buttons, switches, and analog sensors
- [[Neopixel-Guides]] – Mastering RGB LED control and animation
- [[Motors]] – DC, Servo, and Stepper motor reference
- [[Signals-Protocols]] – Serial communication, HID, and PWM

### Making & Fabrication
- [[Making-Materials]] – Paper, wood, metal, and plastic material glossary
- [[Basic-Tools-and-Materials]] – Hammers, pliers, glue, and measuring tools
- [[Digital-Fabrication-Tools]] – Vinyl cutters, laser cutters, and CNC mills
- [[3D-Printing]] – FDM/SLS/SLA overview and Bambu Lab X1 Carbon workflow
- [[3D-Design]] – CAD resources and 3D model sites

---

## 🔭 What is Physical Computing?

Physical Computing means building interactive physical systems by the use of software and hardware that can sense and respond to the analog world.

## Project Types:

**Assistive Tech:** Engineering solutions for accessibility and disability support.

<img width="320" alt="image" src="https://github.com/user-attachments/assets/fb908b3e-5fac-4362-8144-7ae33a290f1b" />

[How Does a blind person pour a cup of hot water](https://[packaged-media.redd.it/v9h777wpzlc61/pb/m2-res_720p.mp4?m=DASHPlaylist.mpd&var=sgpssan&v=1&e=1786399200&s=2198a6d99c2ba3935d14de48d387aaeb1171b957](https://packaged-media.redd.it/v9h777wpzlc61/pb/m2-res_720p.mp4?m=DASHPlaylist.mpd&var=sgpssan&v=1&e=1786399200&s=2198a6d99c2ba3935d14de48d387aaeb1171b957))

<img width="320" alt="Auto Lacing Shoe" src="https://content.instructables.com/FBI/7C8G/GB3W26UF/FBI7C8GGB3W26UF.jpg?frame=true&width=1024&height=1024&fit=bounds" />

[Auto Lacing Shoe](https://www.instructables.com/Power-Laces-the-Auto-lacing-shoe/)

**Alternative Controllers:** Designing custom human-interface devices beyond the keyboard.

<img width="320" alt="image" src="https://github.com/user-attachments/assets/79141105-0408-46cc-9131-d6b23ccc6994" />

[Dino Game](https://x.com/fastworkers6/status/1570198046327046144?t=UiLVz-7baoetalVhFEUnCg&s=09&utm_source=Pinterest&utm_medium=organic)

<img width="320" alt="image" src="https://github.com/user-attachments/assets/ad00c398-cb56-4edf-9706-d82f523fdf4a" />

[Driving Game](https://www.pinterest.com/pin/722687071452726171/)

<img width="320" alt="image" src="https://github.com/user-attachments/assets/d7cc3c02-ac46-4c2f-8750-4a8adc63f99c" />

[Karaokebot](https://www.youtube.com/watch?v=IbHfiO7Sy8U)

[New Interfaces for Musical Expression](https://www.nime.org/)

**Informative:** Visualizing digital data through physical movement or light.

<img width="320" alt="image" src="https://github.com/user-attachments/assets/63bf6356-263c-4e75-8eb0-cd4dfc6dcc06" />

[HKMA Information Centre](https://www.ovaldesign.com.hk/project/hkma-information-centre/)

<img width="320" alt="Spreng Exhibit Easels" src="https://github.com/user-attachments/assets/483ca9ee-d640-40b1-b507-763472edf706" />

Spreng Exhibit Easels

**Robots, Drones & 3D Printers:** Complex motion control and automated fabrication.

<img width="320" alt="image" src="https://github.com/user-attachments/assets/17486b20-243d-4516-a0a0-74d72f356c99" />

[Domino Drone](https://www.youtube.com/watch?v=8HEfIJlcFbs)

<img width="320" alt="Drone" src="https://live.staticflickr.com/5676/21276730630_6380db55a7_b.jpg" />

"[Comelicottero](https://www.flickr.com/photos/105858358@N06/21276730630)" by [wemake_cc](https://www.flickr.com/photos/105858358@N06) is licensed under [CC BY-NC-SA 2.0](https://creativecommons.org/licenses/by-nc-sa/2.0/?ref=openverse).

<img width="320" alt="Makerbot Cupcake" src="https://upload.wikimedia.org/wikipedia/commons/5/58/MakerBot_Spikey_Gear_and_Raft_in_MakerBot_Cupcake_CNC.jpg" />

"[MakerBot Spikey Gear and Raft in MakerBot Cupcake CNC](https://commons.wikimedia.org/w/index.php?curid=16661958)" by [Baminnick](https://commons.wikimedia.org/w/index.php?title=User:Baminnick&action=edit&redlink=1) is licensed under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/?ref=openverse).


Fun!!!


### More Links
- [Physical Computing Pinterest Board](https://www.pinterest.com/zevenrodriguez/physical-computing/)
- [Past Projects](https://docs.google.com/document/d/12L9lgeCu-p1V2WOnRq6v3iG1rKlnCve8DRfgF_nnfC8/edit?usp=sharing)
- [Photo Gallery](https://photos.app.goo.gl/7QG41ZaNGuzxdu6cA)

---

## 🖥️ Hardware Overview

This section covers what a microcontroller is, the different development boards you'll encounter, and the detailed specs of the **Adafruit Circuit Playground Express**.

### What is a Microcontroller?
- A small computer on a single integrated circuit containing a processor core, memory, and programmable input/output peripherals.
- Used in automatically controlled products: automobile engine control systems, implantable medical devices, remote controls, appliances, power tools, and more.

![Small microcontroller board example](images/img-002.png)

### Microcontroller vs Development Boards

![Microcontroller vs Development Board](images/microcontrollervsdevboard.png)

Microcontroller

A microcontroller is a single integrated circuit (IC chip) that contains everything a small computer needs — a processor core, memory, and programmable I/O — all on one tiny chip.

Self-contained chip — no extra board needed
Requires external components (voltage regulators, USB interfaces, crystals) to function in a circuit
Soldered directly onto a custom PCB (printed circuit board)
Extremely compact and low cost (often less than $1–$5)
Used in final products — appliances, cars, medical devices, toys
Requires advanced knowledge to work with directly

💡 Example: ATmega328P (the chip inside an Arduino), ATSAMD21 (the chip inside the Circuit Playground Express)

Development Board

A development board is a ready-to-use circuit board built around a microcontroller that exposes its pins and adds supporting components so you can prototype quickly without advanced electronics knowledge.

Built around a microcontroller — the chip is already soldered on
Exposes pins via headers or pads for easy wiring
Includes built-in USB, power regulation, status LEDs, and reset buttons
Often includes onboard sensors and components (buttons, NeoPixels, microphone, etc.)
Beginner friendly — plug in via USB and start coding immediately
Easy to reprogram as many times as needed

💡 Examples: Adafruit Circuit Playground Express, Arduino Uno, Raspberry Pi, Adafruit Feather

Quick Comparison

Would you like this added to the Hardware Overview section of your Home.md?

Provide your feedback on BizChat
You said:
can i have it in text version
Copilot said:
🖥️ Microcontroller vs Development Board
Microcontroller

A microcontroller is a single integrated circuit (IC chip) that contains everything a small computer needs — a processor core, memory, and programmable I/O — all on one tiny chip.

Single integrated circuit
Contains processor, memory, and I/O peripherals
Requires external components to function (voltage regulators, USB interfaces, crystals)
Soldered directly onto a custom PCB
Extremely compact and low cost (often less than $1–$5)
Used in final products — appliances, cars, medical devices, toys
Requires advanced electronics knowledge to work with directly

💡 Example: ATmega328P (the chip inside an Arduino), ATSAMD21 (the chip inside the Circuit Playground Express)

Development Board

A development board is a ready-to-use circuit board built around a microcontroller that exposes its pins and adds supporting components so you can prototype quickly.

Built around a microcontroller — the chip is already soldered on
Exposes pins via headers or pads for easy wiring
Includes built-in USB, power regulation, status LEDs, and reset buttons
Often includes onboard sensors and components (buttons, NeoPixels, microphone, etc.)
Beginner friendly — plug in via USB and start coding immediately
Easy to reprogram as many times as needed

💡 Examples: Adafruit Circuit Playground Express, Arduino Uno, Raspberry Pi, Adafruit Feather

Common Types of Microcontrollers and Development Boards:

| Pic | AVR | ARM | RISC |

| Board | Processor |
|---|---|
| Microchip PIC | PIC |
| Propeller Parallax | Propeller |
| Arduino | ATMEL |
| Beaglebone | ARM |
| Raspberry Pi | ARM |
| Adafruit Feather | ATSAMD21 ARM Cortex M0 |

### Licensing

**Open Source Software:** Software that can be freely used, changed, and shared by anyone under licenses that comply with the Open Source Definition.

**Open Source Hardware:** The CERN-OHL is to hardware what the GPL is to software — anyone should be able to see, study, modify, and share the design documentation.

## 🚀 Getting Started

This section walks through flashing your Circuit Playground Express, installing an editor, and getting your first program running.

### Getting Started with Circuit Playground Express

[Adafruit Circuit Playground Express Getting Started](https://learn.adafruit.com/adafruit-circuit-playground-express/circuitpython-quickstart)

- When you first plug in the board, double-click the reset button to put the board in **bootloader mode**
- The `CPLAYBOOT` drive loads
- [Download the latest CircuitPython Release](https://circuitpython.org/board/circuitplayground_express/)
- Drag the `.uf2` file onto the `CPLAYBOOT` drive — this flashes the bootloader
- `CPLAYBOOT` → `CIRCUITPY`
- The Circuit Playground Express drive contains:
  - `code.py` – the main program file the Express runs
  - `/lib` folder – add files and folders here to access sensors and peripherals

![Circuit Playground Express drives](images/img-013.png)

#### Resources
- [Welcome to CircuitPython](https://learn.adafruit.com/welcome-to-circuitpython)
- [https://circuitpython.org/](https://circuitpython.org/)

### Getting Started with Python
- [Install Mu Editor](https://codewith.mu/en/)
- [Visual Studio Code](https://code.visualstudio.com/docs/languages/python)
- [https://www.python.org/](https://www.python.org/)
- [https://www.learnpython.org/](https://www.learnpython.org/) *(Great interactive tutorials)*
- [CircuitPython Built-ins](https://learn.adafruit.com/circuitpython-essentials/circuitpython-built-ins)

### Getting Started with Code
- [Circuit Playground Express Documentation and Examples](https://learn.adafruit.com/adafruit-circuit-playground-express/circuitpython-playground)
- [CircuitPython Core Modules](https://circuitpython.readthedocs.io/en/6.0.x/shared-bindings/index.html)

### Adding Libraries
Current Adafruit libraries can be downloaded here: [https://circuitpython.org/libraries](https://circuitpython.org/libraries). Download the version that matches the version of CircuitPython you are running. Library files should be placed in the `lib` folder on your `CIRCUITPY` drive.

![Adding a library to the lib folder](images/img-015.png)

---



### About the [Adafruit Circuit Playground Express](https://www.adafruit.com/product/3333)

This is the board used throughout this course.

![Adafruit Circuit Playground Express](images/img-009.png)
![Adafruit Circuit Playground Express pinout](images/img-010.png)

**ATSAMD21 ARM Cortex M0 Processor, running at 3.3V and 48MHz**

- 10 x mini NeoPixels, each one can display any color
- 1 x Motion sensor (LIS3DH triple-axis accelerometer with tap detection, free-fall detection)
- 1 x Temperature sensor (thermistor)
- 1 x Light sensor (phototransistor) — can also act as a color sensor and pulse sensor
- 1 x Sound sensor (MEMS microphone)
- 1 x Mini speaker with class D amplifier (7.5mm magnetic speaker/buzzer)
- 2 x Push buttons, labeled A and B
- 1 x Slide switch
- Infrared receiver and transmitter
- 8 x alligator-clip friendly input/output pins (I2C, UART, analog inputs, PWM output)
- 7 pads can act as capacitive touch inputs; 1 remaining is a true analog output
- Green "ON" LED and Red board.D13 LED for basic blinking
- Reset button
- 2 MB of SPI Flash storage
- MicroUSB port for programming and debugging
- USB port can act like serial port, keyboard, mouse, joystick, or MIDI

---

## ⚡ Electronics Basics

This section covers electricity fundamentals and the components you'll wire up on a breadboard.

### You Are In a Relationship!
Your computer and the microcontroller have a symbiotic relationship. The computer feeds power (red) and ground (black). The blue wire is the data wire communicating back and forth.

### Anode & Cathode
- **Anode:** Electrode through which positive electric charge flows *into* a device. Usually the positive pole (+).
- **Cathode:** Electrode from which conventional current *leaves* a device. Usually the negative pole (-).

> **Electricity will always follow the path of least resistance.**

![Path of least resistance](images/img-018.gif)

**Watts = Volts × Amps**

| Concept | Water Analogy |
|---|---|
| Volts | Size of the pipe |
| Amps | How much water flows |

- **AC (Alternating Current):** Flow of electric charge periodically reverses direction.
- **DC (Direct Current):** Flow of electric charge is only in one direction.

### Switches
Physical inputs that connect or disconnect metal plates to allow electric current to flow.

![Switch types](images/img-020.png)
![Switch types detail](images/img-021.png)

[Types of Switches – Electronics Basics](https://www.thegeekpub.com/245859/types-of-switches-electronics-basics/)

### Resistors
- Act to reduce current flow and lower voltage levels within circuits.
- Measured in **Ohms**.

![Resistor](images/img-022.jpg)

#### Resistor Types
| Type | Description |
|---|---|
| Potentiometer | Rotary variable resistor |
| Thermistor | Resistance varies with temperature |
| Photoresistor | Light-controlled variable resistor |

### Capacitor
- Used to store energy. Measured in **farads**.
- Common types: Ceramic or Electrolytic.
- Electrolytic capacitors have polarity (+ long leg, - short leg).
- Ceramic capacitors have no polarity.

### LED – Light Emitting Diode
- Two-lead semiconductor light source. Has polarity.
- Long leg: Anode (Positive +)
- Short leg: Cathode (Negative -)

![LED polarity](images/img-037.jpg)

### Relay
- Electrically operated switch using an electromagnet to mechanically operate a switch.
- Used where a low-power signal must control a higher-power circuit.

### Transistor
- Semiconductor device used to amplify and switch electronic signals.
- **NPN:** Add a positive charge to connect 2 negative signals.
- **PNP:** Add a negative charge to connect 2 positive signals.

### Breadboard
A breadboard lets you prototype circuits without soldering, by pushing component legs and jumper wires into a grid of spring-loaded connectors.

![Breadboard basic setup](images/img-049.png)

---

## 💻 Programming Logic

This section covers programming language concepts, Python, CircuitPython, and how a CircuitPython script is structured.

### Programming Languages

| Type | Description | Examples |
|---|---|---|
| **Compiled** | Source code translated into machine instructions | C, C++, Rust, Go |
| **Interpreted** | Code read and executed line by line | JavaScript, Python, Ruby, PHP |

### What is Python?
Python is an interpreted, high-level, general-purpose programming language emphasizing code readability. It supports procedural, object-oriented, and functional programming paradigms.

### What is CircuitPython?
CircuitPython is a programming language designed to simplify experimenting and learning to code on low-cost microcontroller boards.

#### Resources
- [https://circuitpython.org/](https://circuitpython.org/)
- [CircuitPython Essentials](https://learn.adafruit.com/circuitpython-essentials/)

### Anatomy of Code

![Variables, Functions, Class, and Library](images/img-201.png)
![Anatomy of a CircuitPython script](images/img-014.png)

### code.py
Every CircuitPython board runs a file named `code.py` as its main program:

```python
# import libraries
import time    # give access to time based values
import board   # contains access to pins
import digitalio  # lets you input and output digital pulses

# variables and setup

# Infinite Loop
while True:
    # Interaction code begins
    time.sleep(0.01)  # slows down loop
```

---

## 🔌 Input Scripts

This section covers the Circuit Playground Express's inputs and outputs: switches, buttons, digital and analog IO, PWM, and built-in sensors.

### Working with the Slide Switch

```python
import board
import digitalio
import time

slide_switch = digitalio.DigitalInOut(board.SLIDE_SWITCH)
slide_switch.direction = digitalio.Direction.INPUT
slide_switch.pull = digitalio.Pull.UP

while True:
    if(slide_switch.value == True):
        print("Slide True")
    else:
        print("Slide False")
    time.sleep(0.01)
```

### Digital Output – Blink with Delay

Recipe: LED, 220 ohm resistor, signal wire, ground.

```python
import board
import time
import digitalio

led = digitalio.DigitalInOut(board.A0)
led.direction = digitalio.Direction.OUTPUT

while True:
    led.value = True
```

![Digital output wiring](images/img-050.png)

### Digital Input – Basic Button

Recipe: Momentary button, 10k resistor, power, ground, signal wire.

```python
import time
import board
import digitalio
import neopixel

switch = digitalio.DigitalInOut(board.BUTTON_A)
switch.direction = digitalio.Direction.INPUT
switch.pull = digitalio.Pull.DOWN

pixels = neopixel.NeoPixel(board.NEOPIXEL, 10, brightness=0.1, auto_write=False)

while True:
    if switch.value == True:
        pixels.fill((0,255,0))
        pixels.show()
    else:
        pixels.fill((0,0,0))
        pixels.show()
    time.sleep(0.01)
```

![Button wiring](images/img-051.png)

### Analog In

```python
import time
import board
import analogio

analogin = analogio.AnalogIn(board.A1)

while True:
    potVoltage = analogin.value
    print("Analog Voltage:" + str(potVoltage))
    time.sleep(0.1)
```

### PWM – Pulse Width Modulation

A PWM signal is a digital square wave where the frequency is constant, but the duty cycle can be varied between 0 and 100%.

```python
import time
import board
import pwmio

led = pwmio.PWMOut(board.D13, frequency=5000, duty_cycle=0)
curValue = 0

while True:
    curValue = curValue + 64
    if (curValue >= 65536):
        curValue = 0
    led.duty_cycle = curValue
    time.sleep(0.1)
```

![PWM duty cycle](images/img-055.png)

### Advanced Sensors
- [Circuit Playground Express Sensor Guide](https://learn.adafruit.com/adafruit-circuit-playground-express)
- [CircuitPython Libraries](https://circuitpython.org/libraries)

#### Sound Resources
- [Beeps and Boops](https://drive.google.com/file/d/10W9Tr1mUu7hwwg_kaA1Pyoe5LAtUudUi/view?usp=sharing)
- [Playing Audio](https://drive.google.com/file/d/1cvsMk6tsM6eG-zwe650Tx-CU8OUey3Xl/view?usp=drive_link)
- [Detecting Sound](https://drive.google.com/file/d/10slVphYlHZ2PvcRjyCHQG2yZtWwj0iOq/view?usp=sharing)

#### Accelerometer Resources
- [Adafruit LIS3DH Documentation](https://learn.adafruit.com/adafruit-lis3dh-triple-axis-accelerometer-breakout/python-circuitpython)
- [Shake & Tap Example](https://drive.google.com/file/d/10tDcaJeTlKPOl36x6nIs6z2Sw0ALfTyO/view?usp=sharing)

---

## 💡 NeoPixel Guides

NeoPixel is Adafruit's brand for individually-addressable RGB color pixels and strips based on the WS2812, WS2811, and SK6812 LED drivers.

### Setup

```python
pixels = neopixel.NeoPixel(pin, amount, brightness=0.1, auto_write=False)
```

| Parameter | Description |
|---|---|
| `pin` | Pin NeoPixels are connected to |
| `amount` | How many NeoPixels are connected |
| `brightness` | Range from 0 (off) to 1.0 (full brightness) |
| `auto_write` | `True` = auto update (slow); `False` = update on `.show()` (faster) |

![Neopixel wiring](images/img-016.png)

### All Pixels On

```python
import board
import neopixel

RED = (255, 0, 0)
GREEN = (0, 255, 0)
BLUE = (0, 0, 255)
WHITE = (255, 255, 255)
OFF = (0, 0, 0)

pixels = neopixel.NeoPixel(board.NEOPIXEL, 10, brightness=0.1, auto_write=False)

while True:
    pixels.fill(GREEN)
    pixels.show()
```

### Neopixel Blink (no delay)

```python
import board
import time
import neopixel

flipflop = False
startTime = time.monotonic()
interval = 1.0
pixels = neopixel.NeoPixel(board.NEOPIXEL, 10, brightness=0.1, auto_write=False)

while True:
    if time.monotonic() - startTime > interval:
        startTime = time.monotonic()
        if flipflop == False:
            pixels.fill((0,255,0))
            flipflop = True
        else:
            pixels.fill((255,200,0))
            flipflop = False
        pixels.show()
    time.sleep(0.1)
```

### LED Animations Library

Install the `adafruit_led_animation` folder into your `/lib` folder.

[Documentation](https://learn.adafruit.com/circuitpython-led-animations/basic-animations)

```python
import board
import neopixel
from adafruit_led_animation.animation.rainbow import Rainbow

pixels = neopixel.NeoPixel(board.NEOPIXEL, 10, brightness=0.1, auto_write=False)
rainbow = Rainbow(pixels, speed=0.1, period=2)

while True:
    rainbow.animate()
```

Available animations: `Solid`, `Blink`, `ColorCycle`, `Chase`, `Comet`, `Pulse`, `Rainbow`, `RainbowChase`, `RainbowComet`, `RainbowSparkle`, `Sparkle`, `SparklePulse`

---

## 🔧 Motors

Reference for the three motor types you'll encounter in physical computing projects.

### DC Motor

![DC motor](images/img-042.jpg)

The magnetic field in a brush DC motor is produced by current sent through a commutator and brush connected to the rotor. The commutator is an electrical switch that reverses the current direction to produce steady rotating torque.

[DC Motors – IQS Directory](https://www.iqsdirectory.com/articles/electric-motor/dc-motors.html)

### Servo Motor

![Servo motor](images/img-044.jpg)

Consists of a DC motor, gear assembly, and feedback control circuitry. A **PWM signal** controls the servo motor's position via a comparator that generates an error signal from the control and potentiometer reference signals.

- [Servo Example Code](https://drive.google.com/file/d/110CJgYk_xsDYr3auXFtPGWQpiCgg51rw/view?usp=sharing)
- [Servo Motors – Adafruit Documentation](https://learn.adafruit.com/adafruit-circuit-playground-express/circuitpython-servo)
- [Standard Servo Code](https://learn.adafruit.com/using-servos-with-circuitpython/high-level-servo-control#standard-servo-3067160)
- [Continuous Servo Code](https://learn.adafruit.com/using-servos-with-circuitpython/high-level-servo-control#continuous-servo-3028359)

### Stepper Motor

![Stepper motor](images/img-046.png)

By energizing coils step by step in a particular order, the magnetic fields attract or repel the rotor to achieve continuous motion — and stop at any position.

[Stepper Motors and Arduino – How To Mechatronics](https://howtomechatronics.com/tutorials/arduino/stepper-motors-and-arduino-the-ultimate-guide/)

---

## 📡 Signals & Protocols

This section covers how microcontrollers communicate with each other, with sensors, and with your computer.

### Protocol
A system of rules that allow two or more entities of a communications system to transmit information. Protocols define rules, syntax, semantics, and synchronization of communication.

### Serial Communication
Sending data one bit at a time.

- [ASCII Table](https://www.asciitable.com/)

![USB connector types](images/img-012.png)

### Serial Bus Types

| Protocol | Use |
|---|---|
| CAN | Vehicle bus |
| DMX512 | Theatrical lighting control |
| Ethernet | Network communication |
| I²C | Multi-drop serial bus |
| MIDI | Electronic musical instruments |
| SPI | Serial peripheral interface |
| USB | Connecting peripherals to computers |
| RS-232 | Low-speed serial ports |

### HID (Human Interface Device)
A type of computer device used by humans for input and output.

- [Keyboard Example](https://drive.google.com/file/d/14uJP0vOMHU9GdydAf0YPfgxQOwj5Zozs/view?usp=sharing)
- [Mouse Example](https://drive.google.com/file/d/17J8gRmuiLCSkrvzKvhYS_eAbxj4f9hoa/view?usp=sharing)

### Integrating with Unity
- [Import Unity Package](https://drive.google.com/file/d/1fi5gDRD20yZyeFxkt_IKmUQmzsRi9C7J/view?usp=sharing)
- [Python Examples](https://drive.google.com/drive/folders/11QQ_CRRSTilKCT_X0h2i3Wfe-O8fPnAS?usp=sharing)
- [Ardity Plugin](https://ardity.dwilches.com/)

### Firmata
[Firmata](https://github.com/firmata/arduino) is a protocol for talking to and controlling Arduino-compatible boards from Python and other languages running on your computer.

[Firmata Example Python Code – Adafruit](https://learn.adafruit.com/circuit-playground-firmata/example-python-code)

---

## 🧱 Making Materials

An overview of common materials used for physical computing enclosures, wearables, and fabrication projects.

### Paper Types

Paper comes in different weights and thicknesses.

| Paper Weight Guide | |
|---|---|
| **Light** | 74–80 lb Text / 110–120 gsm |
| **Medium** | 65–80 lb Cover / 175–215 gsm |
| **Heavy** | 92–100 lb Cover / 250–270 gsm |
| **Heavier** | 110–140 lb Cover / 298–378 gsm |

| Type | Description |
|---|---|
| Printer Paper | Very thin, low-grade paper |
| Bristol | Drawing paper glued under pressure to form multi-ply sheets |
| Tracing / Vellum | Translucent/transparent |
| Chipboard | Sturdy, heavyweight, neutral-colored paperboard |

![Paper types](images/img-064.png)

### Wood Types

| Category | Examples |
|---|---|
| Solid | Oak, Cherry, Mahogany, Cedar, Pine |
| Plywood | Multiple thin layers glued together; may have a finishing layer |
| Softwoods | Balsa |
| Composites | MDF (Medium Density Fibreboard), Hardboard |
| Veneer | Thin sheet of wood |

![Wood types](images/img-065.jpg)

### Metal Types
- Aluminum
- Steel
- Stainless Steel
- Copper

[Metal Facts](http://www.myinterestingfacts.com/metal-facts/)

### Plastic Types

[Eleven Most Important Plastics](https://www.creativemechanisms.com/blog/eleven-most-important-plastics)

| Plastic | Notes |
|---|---|
| Acrylic | Rigid, transparent sheets — common in laser cutting |
| Plexi-Glass | Shatter-resistant alternative to glass |
| Nylon | Flexible, strong, used in 3D printing |
| ABS | Durable thermoplastic (LEGOs, 3D printing) |
| PLA | Biodegradable, recommended for FDM printing |
| Mylar | Thin polyester film, used in fabrication |

### Glue Types

![Common Glue Types](images/glue-types.png)

| Glue | Best For | Notes |
|---|---|---|
| **Wood Glue** | Woodworking, carpentry, furniture | PVA-based; dries clear; clamp 30–60 min; water cleanup |
| **Super Glue** | Small repairs, tight joints | Cyanoacrylate; bonds in seconds; brittle when dry |
| **Epoxy** | Heavy-duty, multi-material bonding | Two-part (resin + hardener); waterproof; fills gaps |
| **Elmer's Glue** | Paper, fabric, light crafts | Non-toxic, washable, flexible; not waterproof |
| **Contact Cement** | Laminates, leather, rubber | Apply to both surfaces; instant bond; no repositioning |

---

## 🛠️ Basic Tools & Materials

### Hammers

![Common Hammers](images/hammers.png)

| Hammer | Description | Best For |
|---|---|---|
| **Claw Hammer** | Flat striking face + forked curved claw; wood or fiberglass handle | Driving and pulling nails; general carpentry |
| **Ball Peen Hammer** | Flat face + rounded dome ball end | Shaping metal, peening, striking punches and chisels |
| **Mallet** | Large cylindrical rubber, wood, or plastic head | Striking without marking surfaces; driving chisels; fitting joints |

### Fastening Tools

![Fastening Tools](images/fastening-tools.png)

| Tool | Tip Type | Common Sizes | Best For |
|---|---|---|---|
| **Allen Key / Hex Key** | L-shaped hexagonal | Metric & Imperial | Hex socket screws, set screws, furniture assembly |
| **Phillips Screwdriver** | Cross-shaped (+) | #0, #1, #2, #3 | Most common screw type in electronics and hardware |
| **Flat Head Screwdriver** | Single flat blade | Various widths | Slotted screws in electrical work and older equipment |
| **Torx Screwdriver** | 6-point star | T5, T10, T15, T20, T25 | Electronics, automotive, precision equipment |

### Pliers & Wire Tools

![Common Hand Tools](images/hand-tools.png)

| Tool | Description | Best For |
|---|---|---|
| **Wire Strippers** | Multiple AWG-sized notches; built-in cutter | Removing wire insulation cleanly for soldering or connectors |
| **Needle Nose Pliers** | Long tapered jaws; serrated grip | Gripping small components, bending leads, tight spaces |
| **Wire Snips / Flush Cutters** | Flat cutting face; spring-loaded | Trimming component leads after soldering, cutting wire to length |

### Measuring Tools

#### Digital Caliper

![Parts of a Digital Caliper](images/digital-caliper.png)

| # | Part | Function |
|---|---|---|
| 1 | **Outside Jaws** | Measure outer dimensions (width, diameter) |
| 2 | **Inside Jaws** | Measure inner dimensions (hole diameter) |
| 3 | **Depth Rod** | Measure depth of holes or slots |
| 4 | **Digital Display / LCD** | Shows current measurement in mm or inches |
| 5 | **Zero / Reset Button** | Resets display to 0.00 at any position |
| 6 | **mm/inch Button** | Switches between millimeters and inches |
| 7 | **Main Scale** | Graduated markings for measurement reference |
| 8 | **Thumb Roller** | Smooth, precise sliding of the movable jaw |
| 9 | **Lock Screw** | Locks the jaw to hold a measurement |
| 10 | **Step Jaws** | Measures step distances between parallel surfaces |

- [Using Calipers (PDF)](https://littlemachineshop.com/images/gallery/Instructions/UsingCalipers.pdf)
- [Dimension Worksheet](https://drive.google.com/file/d/17_7xzmuSrcPh3VEnVwkboEtPIxbdgVeV/view?usp=sharing)

---

## 🖨️ Digital Fabrication Tools

Digital manufacturing is an integrated approach to manufacturing centered around a computer system.

| Tool | Primary Use |
|---|---|
| Vinyl Cutter | Cuts flat materials (paper, cardstock, fabric, vinyl) |
| Laser Cutter | Cuts and engraves using a laser beam |
| CNC Machine | Mills materials using computer-controlled movements |
| 3D Printer | Builds objects layer by layer from digital files |

### Vinyl Cutter (Cricut)

- [Introduction: Design Space Tour](https://learn.cricut.com/)
- [Cricut Site](https://home.cricut.com/cricut-maker)
- [Cricut Design Software](https://design.cricut.com/)

**Materials:** Paper, Cardstock, Chipboard, Felt, Cloth

**Common Blades & Tools:**

| Tool | Use |
|---|---|
| Fine-Point Blade | Light to medium-weight materials |
| Deep-Point Blade | Magnet, chipboard, thick cardstock |
| Knife Blade | Balsa wood, leather, matboard |
| Rotary Blade | Delicate papers, unbacked fabric |
| Scoring Stylus | Fold lines for cards, envelopes, boxes |

**Other Resources:**
- [https://www.templatemaker.nl/en](https://www.templatemaker.nl/en/)
- [https://openclipart.org/](https://openclipart.org/)

### Laser Cutter (Beambox)

**Modes:**
- **Cutting** – Cuts all the way through material
- **Vector Engraving** – Follows the path of lines at lower power
- **Raster Engraving** – Acts like a printer, flashing at each dot

**Important Links:**
- [Flux 3D Website](https://flux3dp.com/beambox/)
- [Laser Cutter Guides](https://support.flux3dp.com/hc/en-us/categories/360000121176-Beambox-Guide)

**Materials Available at [B.E. W.R. Miller Fabrication Lab](https://www.arc.miami.edu/resources/facilities/fabrication-lab/index.html):**

| Material | Thickness |
|---|---|
| Acrylic | 1/16", 1/8", 1/4" |
| Plywood | 1/8", 1/4" |
| Chipboard | 2 ply |
| Bristol Paper | – |
| Black Museum Board | – |

> ⚠️ **Not Approved:** Lexan, PVC, Styrene, Polyesters, PET films, Polypropylene, Vinyl, Glass, Metal

### CNC Machine (Nomad 883 Pro)

Computer Numerical Control (CNC) machines process materials by following coded programmed instructions (G-code).

- [Carbide 3D Site](http://carbide3d.com/nomad/)
- [Carbide Motion](http://docs.carbide3d.com/assembly/#carbide-motion)
- [Carbide Create](http://docs.carbide3d.com/assembly/carbidecreate/)
- [Numerical Control – Wikipedia](https://en.wikipedia.org/wiki/Numerical_control)

---

## 🖨️ 3D Printing

3D printing (additive manufacturing) makes three-dimensional solid objects from a digital file by laying down successive layers of material.

[3D Printer Types](https://www.hubs.com/knowledge-base/types-of-3d-printing/)

### Printer Types

| Type | Description |
|---|---|
| **FDM** (Fused Deposition Modeling) | Melts and extrudes filament layer by layer |
| **SLS** (Selective Laser Sintering) | Fuses powder using a laser |
| **SLA** (Stereolithography) | Cures liquid resin using UV light |

### Filament Materials

| Material | Notes |
|---|---|
| PLA | Recommended; biodegradable |
| ABS | Durable (LEGOs) |
| PVA | Water soluble (supports) |
| PET | Food safe |

### Bambu Lab X1 Carbon Workflow

1. [Download Bambu Studio](https://bambulab.com/en/download/studio)
2. Import your model (3MF or STL)
3. Set machine, plate type, and layer height
4. Enable supports if needed
5. Slice the plate
6. Export sliced file to SD card
7. Insert SD card into printer
8. Press Print and select your file
9. Choose your filament and press Print
10. Wait for print to start and verify everything is OK

> ⚠️ **Make sure the build plate is aligned on all four corners before printing.**

### On-Campus 3D Printing Resources
- [UM Creative Studio](https://www.library.miami.edu/creative-studio/index.html)
- [UM SoA Fabrication Lab](https://www.arc.miami.edu/resources/labs-and-centers/fabrication-lab/3d-printing/index.html)

### 3D Model Sites
- [Thingiverse](https://www.thingiverse.com/)
- [Printables](https://www.printables.com/)
- [MakerWorld](https://makerworld.com/en)
- [MyMiniFactory](https://www.myminifactory.com)
- [Cults3D](https://cults3d.com/en)
- [Pinshape](https://pinshape.com/)

---

## 🎨 3D Design

Resources for learning CAD tools and finding 3D models before you fabricate a design.

### Intro
- [Types of Design Software](https://www.3dhubs.com/knowledge-base/3d-modeling-cad-software)
- [Using Calipers](https://littlemachineshop.com/images/gallery/Instructions/UsingCalipers.pdf)
- [Dimension Worksheet](https://drive.google.com/file/d/17_7xzmuSrcPh3VEnVwkboEtPIxbdgVeV/view?usp=sharing)

### Onshape Tutorials
- [Onshape for Education](https://www.onshape.com/en/education/)
- [Onshape – Navigating UI](https://learn.onshape.com/courses/navigating-onshape)
- [Fundamentals 2: Sketching](https://learn.onshape.com/courses/fundamentals-sketching)

### General Resources
- [Paper Box Maker](http://www.templatemaker.nl/)
- [3D Hubs All Things Making Knowledgebase](https://www.3dhubs.com/knowledge-base/)

### 3D Model Sites
- [Thingiverse](https://www.thingiverse.com/)
- [Printables](https://www.printables.com/)
- [MakerWorld](https://makerworld.com/en)
- [MyMiniFactory](https://www.myminifactory.com)
- [Cults3D](https://cults3d.com/en)

---

*Physical Computing & Wearables Wiki — University of Miami, Department of Interactive Media*
