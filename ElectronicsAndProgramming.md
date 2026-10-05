# Electronics & Programming

## What is Physical Computing?

Physical Computing means building interactive physical systems by the use of software and hardware that can sense and respond to the analog world.

![Interactive System](images/img-001.png)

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

#### Microcontroller

A microcontroller is a single integrated circuit (IC chip) that contains everything a small computer needs — a processor core, memory, and programmable I/O — all on one tiny chip.

* Self-contained chip — no extra board needed
* Requires external components (voltage regulators, USB interfaces, crystals) to function in a circuit
* Soldered directly onto a custom PCB (printed circuit board)
* Extremely compact and low cost (often less than $1–$5)
* Used in final products — appliances, cars, medical devices, toys
* Requires advanced knowledge to work with directly

💡 Example: ATmega328P (the chip inside an Arduino), ATSAMD21 (the chip inside the Circuit Playground Express)

#### Development Board

A development board is a ready-to-use circuit board built around a microcontroller that exposes its pins and adds supporting components so you can prototype quickly without advanced electronics knowledge.

* Built around a microcontroller — the chip is already soldered on
* Exposes pins via headers or pads for easy wiring
* Includes built-in USB, power regulation, status LEDs, and reset buttons
* Often includes onboard sensors and components (buttons, NeoPixels, microphone, etc.)
* Beginner friendly — plug in via USB and start coding immediately
* Easy to reprogram as many times as needed

💡 Examples: Adafruit Circuit Playground Express, Arduino Uno, Raspberry Pi, Adafruit Feather


### ⚙️ Microcontroller Architectures: PIC vs AVR vs ARM vs RISC-V
#### 🔵 PIC (Peripheral Interface Controller)

Developed by Microchip Technology, PIC is one of the oldest and most widely used microcontroller families. It uses a Harvard architecture (separate memory for instructions and data) and a reduced instruction set.

Proprietary architecture owned by Microchip Technology
Very low power consumption
Wide range of sizes from 8-bit to 32-bit
Large library of peripheral support (timers, ADC, UART, SPI, I2C)
Popular in industrial and embedded systems
Programmed using MPLAB IDE and a PICkit programmer

💡 Examples: PIC16F877A, PIC18F4550, PIC32MX 🛠️ Found in: automotive systems, home appliances, industrial controllers

#### 🟢 AVR

Developed by Atmel (now owned by Microchip), AVR is an 8-bit/32-bit RISC microcontroller architecture. It was one of the first to use on-chip flash memory for program storage, making it easy to reprogram.

Clean, beginner-friendly architecture
Modified Harvard architecture
Runs at lower voltages (1.8V–5.5V)
The backbone of the original Arduino platform
Programmed using Arduino IDE, AVR-GCC, or Atmel Studio
Strong community support and documentation

💡 Examples: ATmega328P (Arduino Uno), ATtiny85, ATmega2560 (Arduino Mega) 🛠️ Found in: Arduino boards, DIY electronics, hobby robotics, wearables

#### 🟠 ARM (Advanced RISC Machine)

ARM is not a chip — it is an architecture licensed to other manufacturers. ARM Holdings designs the instruction set and core, then companies like STMicroelectronics, NXP, Nordic, and Adafruit license it to build their own chips. ARM is the most widely used processor architecture in the world.

32-bit and 64-bit architecture
Extremely power efficient — dominant in mobile and embedded devices
Comes in different core families:
Core Family	DescriptionCortex-M0 / M0+	Ultra low power, simple microcontrollers
Cortex-M3 / M4	More performance, DSP capabilities
Cortex-M7	High performance embedded
Cortex-A	Application processors (phones, tablets)
Programmed using C/C++, CircuitPython, MicroPython, or Arduino IDE

💡 Examples: ATSAMD21 Cortex-M0+ (Circuit Playground Express), STM32, nRF52840, Teensy, Raspberry Pi Pico (RP2040) 🛠️ Found in: smartphones, tablets, wearables, drones, IoT devices, laptops

#### 🟣 RISC-V (Reduced Instruction Set Computer – Five)

RISC-V is a modern, open-source instruction set architecture (ISA) — meaning anyone can design a chip using it without paying licensing fees. It is rapidly growing in popularity as an alternative to ARM.

Completely open-source and royalty-free
Modular design — you only include the instructions you need
32-bit, 64-bit, and 128-bit variants
Growing ecosystem of development boards and toolchains
Backed by major companies: Google, NVIDIA, Western Digital, SiFive
Programmed using C/C++, Rust, MicroPython

💡 Examples: ESP32-C3 (WiFi + RISC-V), SiFive HiFive1, Milk-V Duo, GD32VF103 🛠️ Found in: IoT devices, research chips, emerging embedded systems

#### 🔴 FPGA (Field-Programmable Gate Array)

An FPGA is fundamentally different from the others — it is not a microcontroller at all. Instead of running software on a fixed processor, an FPGA is a chip whose hardware logic can be reprogrammed. You are literally designing the circuit itself, not writing code to run on one.

Made up of thousands to millions of configurable logic blocks (CLBs) connected by programmable interconnects
Hardware is reconfigurable — you define what the chip does at the hardware level
Programmed using HDL (Hardware Description Languages) such as VHDL or Verilog
Extremely fast and parallel — can perform many operations simultaneously
High power consumption compared to microcontrollers
Steep learning curve — requires understanding of digital logic and circuit design
Used when you need custom hardware acceleration, ultra-low latency, or signal processing
FPGA Vendor	Popular FamiliesXilinx (AMD)	Spartan, Artix, Zynq
Intel (Altera)	Cyclone, Arria, Stratix
Lattice	iCE40, ECP5
Microchip	PolarFire

💡 Examples: Xilinx Spartan-7, Intel Cyclone V, Lattice iCE40, Zynq-7000 🛠️ Found in: telecommunications, aerospace, military, medical imaging, video processing, cryptocurrency mining, AI accelerators

| | PIC | AVR | ARM | RISC-V | FPGA |
|---|---|---|---|---|---|
| **Developer** | Microchip Technology | Atmel / Microchip | ARM Holdings | Open Source | Various (Xilinx, Intel, Lattice) |
| **Type** | Microcontroller | Microcontroller | Microcontroller | Microcontroller | Reconfigurable Hardware |
| **Bit Width** | 8 / 16 / 32-bit | 8 / 32-bit | 32 / 64-bit | 32 / 64-bit | Not applicable |
| **Architecture** | Harvard RISC | Modified Harvard RISC | Modified Harvard RISC | RISC | Configurable Logic Blocks |
| **License** | Proprietary | Proprietary | Licensed (royalty fee) | Open & Free | Proprietary |
| **Power Use** | Very Low | Low | Very Low | Very Low | High |
| **Ease of Use** | Moderate | Beginner Friendly | Moderate | Advanced | Very Advanced |
| **Community** | Large | Very Large | Massive | Growing | Specialized |
| **Cost** | Low | Low | Low–Medium | Low | High |
| **Programmed With** | MPLAB / C | Arduino IDE / C | C/C++ / Python | C / Rust | VHDL / Verilog |
| **Best For** | Industrial, automotive | Hobby, 

![Microcontroller Architecture](images/microarch.png)

### Licensing

**Open Source Software:** Software that can be freely used, changed, and shared by anyone under licenses that comply with the Open Source Definition.

**Open Source Hardware:** The CERN-OHL is to hardware what the GPL is to software — anyone should be able to see, study, modify, and share the design documentation.


## 🚀 Getting Started

This section walks through flashing your Circuit Playground Express, installing an editor, and getting your first program running.

### Getting Started with Circuit Playground Express

- When you first plug in the board, double-click the reset button to put the board in **bootloader mode**
- The `CPLAYBOOT` drive loads
- [Download the latest CircuitPython Release](https://circuitpython.org/board/circuitplayground_express/)
- Drag the `.uf2` file onto the `CPLAYBOOT` drive — this flashes the bootloader
- `CPLAYBOOT` → `CIRCUITPY`
- The Circuit Playground Express drive contains:
  - `code.py` – the main program file the Express runs
  - `/lib` folder – add files and folders here to access sensors and peripherals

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
## What are Neopixels?

"NeoPixel" is Adafruit's brand for individually-addressable RGB color pixels and strips based on the WS2812, WS2811 and SK6812 LED/drivers, using a single-wire control protocol.

#### Setup

```python
pixels = neopixel.NeoPixel(pin, amount, brightness=0.1, auto_write=False)
```

- `pin`: pin neopixels are connected to
- `amount`: how many neopixels are connected to the pin
- `brightness`: (range from 0 off to 1.0 full brightness)
- `auto_write=True` pixels automatically update when a color is set. Update process is slow.
- `auto_write=False` pixels will update when you call `pixelVariable.show()`. Faster process.

![Neopixel wiring](images/img-016.png) ![Neopixel wiring detail](images/img-017.png)

## Animating Neopixels

### All Pixels On - allpixelson.py

These examples show the basic setup for neopixels.

```python
"""CircuitPython Essentials NeoPixel example"""
import board
import neopixel

# The values below are tuples. A collection which is ordered and unchangeable.
RED = (255, 0, 0)
YELLOW = (255, 150, 0)
GREEN = (0, 255, 0)
CYAN = (0, 255, 255)
BLUE = (0, 0, 255)
PURPLE = (180, 0, 255)
WHITE = (255, 255, 255)
OFF = (0, 0, 0)

pixels = neopixel.NeoPixel(board.NEOPIXEL, 10, brightness=0.1, auto_write=False)
'''
pin: pin neopixels are connected to
amount: how many neopixels are connected to the pin
brightness: (range from 0 off to 1.0 full brightness)
auto_write=True pixels automatically update when a color is set. Update process is slow.
auto_write=False pixels will update when you call the pixelVariable.show() Faster process.
'''
while True:
        pixels.fill(GREEN)
        pixels.show()
```

### Slide with neopixels - slideWithNeoPixels.py

```python
import board
import digitalio
import time
import neopixel

slide_switch = digitalio.DigitalInOut(board.SLIDE_SWITCH)
slide_switch.direction = digitalio.Direction.INPUT
slide_switch.pull = digitalio.Pull.UP

pixels = neopixel.NeoPixel(board.NEOPIXEL, 10, brightness=0.1, auto_write=False)

RED = (255, 0, 0)
YELLOW = (255, 150, 0)
GREEN = (0, 255, 0)
CYAN = (0, 255, 255)
BLUE = (0, 0, 255)
PURPLE = (180, 0, 255)
WHITE = (255, 255, 255)
OFF = (0, 0, 0)

while True:
  #print(slide_switch.value)
  if(slide_switch.value == True):
      print("Slide True: Electricity is flowing through the circuit")
      #pixels.fill((0,255,0))
      pixels.fill(WHITE)
      pixels[0] = (127,255,0)
      pixels[9] = (127,255,0)
      pixels.show()
  else:
      print("Slide False: No Electricity is flowing through the circuit")
      #pixels.fill((0,0,0))
      pixels.fill(OFF)
      pixels.show()
  time.sleep(0.1)
```

### Neopixel Blink with Delay - neopixelblink.py

```python
import board
import time
import neopixel

interval = 1.0 #increase or decrease to speed up or slow down blink

pixels = neopixel.NeoPixel(board.NEOPIXEL, 10, brightness=0.1, auto_write=False)

while True:

    pixels.fill((0,255,0))
    pixels.show()
    time.sleep(interval)

    pixels.fill((255,200,0))
    pixels.show()
    time.sleep(interval)

    time.sleep(0.1)# Write your code here :-)
```

### Neopixel Blink (no delay) - neopixelblink.py

This example removes `time.sleep` and uses `time.monotonic()`, which is a running stopwatch that starts when the microcontroller software begins. When the interval time is hit, the program looks at the `flipflop` variable and changes its state every interval period, which then controls when the LED turns on or off.

```python
import board
import time
import neopixel

flipflop = False
startTime = time.monotonic() # Starts counting when the program runs
interval = 1.0 #increase or decrease to speed up or slow down blink

pixels = neopixel.NeoPixel(board.NEOPIXEL, 10, brightness=0.1, auto_write=False)

while True:

        print("current time:" + str(time.monotonic()))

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

Timer explained (`now - startTime > interval`):

```
0 - 0 > 1.0 False
0.1 - 0 > 1.0 False
0.2 - 0 > 1.0 False
0.3 - 0 > 1.0 False
0.5 - 0 > 1.0 False
1.0 - 0 > 1.0 False
1.1 - 0 > 1.0 True   -> startTime = 1.1
1.2 - 1.1 > 1.0 False
1.3 - 1.1 > 1.0 False
1.4 - 1.1 > 1.0 False
2.2 - 1.1 > 1.0 True  -> startTime = 2.2
```

### Color Loop - colorloop.py

In this example we loop through a list of colors. `colors = []` is a list, which is a collection of values. To loop through these values we use an index number to reference which value we want in the list. Example `color[0]` will give us the group of values `(255,0,0)` which we will use to represent red. In this list we have a collection of tuples.

```python
import time
import board
import neopixel

# colors = [] is a list, which is a collection of values. To loop through these values we use an index number to reference which value we want in the list. Example color[0] will give use the group of values (255,0,0) which we will use to represent red.
# In this list we have collection of tuples
colors = [(255, 0, 0),(255, 150, 0),(0, 255, 0),(0, 255, 255),(0, 0, 255),(180, 0, 255),(255, 255, 255),(0, 0, 0)]

startTime = time.monotonic()
interval = 1.0
currentColor = -1

pixels = neopixel.NeoPixel(board.NEOPIXEL, 10, brightness=0.1, auto_write=False)

# the len() function gives you the size of a group of items
print(len(colors))

while True:

        if time.monotonic()-startTime > interval:
             startTime = time.monotonic()
             currentColor = currentColor + 1
             if currentColor >= len(colors):
                currentColor = -1
             pixels.fill(colors[currentColor])
             pixels.show()
```

### Random Colors - randomcolors.py

In this example we use a `for` loop in Python to iterate through a collection. The `range()` function creates a sequence of numbers, which allows us to set all of the pixels off. We use `random.randint(int,int)` to get a whole number from a range - one call picks which pixel to change, and three more pick the R, G, and B values.

```python
import time
import board
import neopixel
import random

startTime = time.monotonic()
interval = 1.0

pixels = neopixel.NeoPixel(board.NEOPIXEL, 10, brightness=0.1, auto_write=False)

while True:
    if time.monotonic() - startTime > interval: 
        startTime = time.monotonic()
        # for loops in python allow use to itterate through a collection. The range function creates a sequence of numbers.
        for neoPixelNum in range(len(pixels)):
            pixels[neoPixelNum] = (0,0,0)
            pixels.show()
        # random.randint(int,int) gives you a whole number from a range. We use the random.randint to set which pixel we want to set the color on and what color to set.
        randomPixel = random.randint(0,len(pixels)-1)  
        pixels[randomPixel] = (random.randint(0, 255),random.randint(0,255),random.randint(0,255))
        pixels.show()
```

### Fade Up All Pixels - fadeUpAllPixelsLoop.py

```python
"""CircuitPython Essentials NeoPixel example"""
import time
import board
import neopixel

fadeValue = 0
startTime = time.monotonic()
interval = 0.01

pixels = neopixel.NeoPixel(board.NEOPIXEL, 10, brightness=0.1, auto_write=False)

while True:
    now = time.monotonic()
    #print("current time:" + str(now))
    if now - startTime > interval:
        startTime = time.monotonic()
        fadeValue=fadeValue+1
        if fadeValue > 255:
            fadeValue = 0
        for neoPixelNum in range(len(pixels)):
            pixels[neoPixelNum] = (fadeValue,0,0)
            pixels.show()
```

### Fade Up Down All Pixels - fadeUpDownAllPixels.py

```python
import time
import board
import neopixel

fadeValue = 0
fadeToggle = False
startTime = time.monotonic()
interval = 0.01
increase = 5

pixels = neopixel.NeoPixel(board.NEOPIXEL, 10, brightness=0.1, auto_write=False)

while True:
    now = time.monotonic()
    #print("current time:" + str(now))
    if now - startTime > interval:
        startTime = time.monotonic()
        # fadeValue is greater than or equal to 255
        if(fadeValue >= 255):
            fadeToggle = True
        # fadeValue is less than or equal to 0
        if(fadeValue <= 0):
            fadeToggle = False

        if(fadeToggle == False):
            fadeValue=fadeValue+increase
        
        if(fadeToggle == True):
            fadeValue = fadeValue-increase

    for neoPixelNum in range(len(pixels)):
        pixels[neoPixelNum] = (fadeValue,0,0)
        pixels.show()
```

### Fade Up Color Change - fadeUpcolorchange.py

```python
"""CircuitPython Essentials NeoPixel example"""
import time
import board
import neopixel

colors = [(255,127,0),(0,255,127),(127,0,255)]
currentcolor = 0

fadeValueR = 0
fadeValueG = 0
fadeValueB = 0

fadeDoneR = False
fadeDoneG = False
fadeDoneB = False

startTime = time.monotonic()
interval = 0.01

pixels = neopixel.NeoPixel(board.NEOPIXEL, 10, brightness=0.1, auto_write=False)

while True:
    #print("current time:" + str(now))
    if time.monotonic() - startTime > interval:
        startTime = time.monotonic()

        if fadeValueR < colors[currentcolor][0]:
            fadeValueR=fadeValueR+1

        if fadeValueG < colors[currentcolor][1]:
            fadeValueG=fadeValueG+1

        if fadeValueB < colors[currentcolor][2]:
            fadeValueB=fadeValueB+1

        if fadeValueR == colors[currentcolor][0]:
            fadeDoneR=True

        if fadeValueG == colors[currentcolor][1]:
            fadeDoneG=True

        if fadeValueB == colors[currentcolor][2]:
            fadeDoneB=True

        if(fadeDoneR == True and fadeDoneG == True and fadeDoneB == True):
            #new color
            fadeDoneR=False
            fadeDoneG=False
            fadeDoneB=False
            fadeValueR = 0
            fadeValueG = 0
            fadeValueB = 0
            currentcolor=currentcolor+1
            if(currentcolor > len(colors)-1):
                currentcolor = 0

        for neoPixelNum in range(len(pixels)):
            pixels[neoPixelNum] = (fadeValueR,fadeValueG,fadeValueB)
            pixels.show()
```

## LED Animations Library

In the libraries folder, find the `adafruit_led_animation` folder and copy it to your `lib` folder. Documentation: [https://learn.adafruit.com/circuitpython-led-animations/basic-animations](https://learn.adafruit.com/circuitpython-led-animations/basic-animations)

Basic animations include: solid, blink, colorcycle, chase, comet, and pulse.

```python
from adafruit_led_animation.animation.______ import _____
```

Available colors (`from adafruit_led_animation.color import _____`): RED, YELLOW, ORANGE, GREEN, TEAL, CYAN, BLUE, PURPLE, MAGENTA, WHITE, BLACK, GOLD, PINK, AQUA, JADE, AMBER, OLD_LACE

```python
import board
import neopixel
from adafruit_led_animation.animation.solid import Solid
from adafruit_led_animation.color import PINK

pixels = neopixel.NeoPixel(board.NEOPIXEL, 10, brightness=0.1, auto_write=False)

solid = Solid(pixels, color=PINK)

while True:
        solid.animate()
```

### Basic Rainbow

[Rainbow Documentation](https://learn.adafruit.com/circuitpython-led-animations/rainbows). Options: rainbow, rainbowchase, rainbowcomet, and rainbowsparkle.

```python
import board
import neopixel
from adafruit_led_animation.animation.rainbow import Rainbow
from adafruit_led_animation.color import PINK

pixels = neopixel.NeoPixel(board.NEOPIXEL, 10, brightness=0.1, auto_write=False)

rainbow = Rainbow(pixels, speed=0.1, period=2)

while True:
        rainbow.animate()
```

- `rainbow = Rainbow(pixels, speed=0.1, period=2)`
- `rainbow_chase = RainbowChase(pixels, speed=0.1, size=5, spacing=3)`
- `rainbow_comet = RainbowComet(pixels, speed=0.1, tail_length=7, bounce=True)`
- `rainbow_sparkle = RainbowSparkle(pixels, speed=0.1, num_sparkles=15)`

### Basic Sparkle

[Sparkle Documentation](https://learn.adafruit.com/circuitpython-led-animations/sparkle)

```python
sparkle = Sparkle(pixels, speed=0.05, color=AMBER, num_sparkles=10)
sparkle_pulse = SparklePulse(pixels, speed=0.05, period=3, color=JADE)
```

```python
import board
import neopixel
from adafruit_led_animation.animation.sparkle import Sparkle

pixels = neopixel.NeoPixel(board.NEOPIXEL, 10, brightness=0.1, auto_write=False)

sparkle = Sparkle(pixels, speed=0.3, color=(127,127,0), num_sparkles=10)

while True:
        sparkle.animate()
```

## Advanced Sensors

- [Circuit Playground Express Sensor Guide](https://learn.adafruit.com/adafruit-circuit-playground-express)
- [Circuit Python Libraries](https://circuitpython.org/libraries)
- [Basic Component Overview Video](https://drive.google.com/file/d/1uuAidg_ZTXW-95NKnWk5GawGqTOcT-VX/view?usp=sharing)

### Motors


#### DC Motor

![DC motor](images/img-042.jpg)

The magnetic field in a brush DC motor is produced by current sent through a commutator and brush that are connected to the rotor. Brushes are made of carbon and can be separately excited or self excited. The stator is the enclosure that contains the components of the motor and contains the magnetic field. The commutator is an electrical switch that reverses the current between the rotor and the external power source. It is a method of applying electrical current to the windings and produces a steady rotating torque by reversing the current direction.

![DC motor diagram](images/img-043.jpg)

[DC Motors - IQS Directory](https://www.iqsdirectory.com/articles/electric-motor/dc-motors.html)

#### Servo Motor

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

#### Stepper Motor

![Stepper motor](images/img-046.png)

When we energize or let current flow through the coils, particular magnetic fields are generated in the stator that either attract or repel the rotor. By activating the coils step by step, one after another in a particular order, we can achieve continuous motion of the rotor - and we can also make it stop at any position.

[Stepper Motors and Arduino - How To Mechatronics](https://howtomechatronics.com/tutorials/arduino/stepper-motors-and-arduino-the-ultimate-guide/)


### Sound

- [Beeps and Boops](https://github.com/zevenrodriguez/PhysicalComputing-Wearables/blob/main/GeneralExamples/sound/basictone.py)
- [Beeps and Boops Through Built-In Speaker](https://github.com/zevenrodriguez/PhysicalComputing-Wearables/blob/main/GeneralExamples/sound/sinewave.py)

#### Playing WAV Files
- [Sound and Time](https://github.com/zevenrodriguez/PhysicalComputing-Wearables/blob/main/GeneralExamples/sound/soundandtiming.py)
- [Sound files](https://github.com/zevenrodriguez/PhysicalComputing-Wearables/tree/main/GeneralExamples/sound/SoundFiles)
- [Preparing sound files](https://learn.adafruit.com/microcontroller-compatible-audio-file-conversion)

### Sound Input

- [Sound Input Video](https://drive.google.com/file/d/1un9lY5mEz-ML8RlR7um9Ydf9CoZOj78V/view?usp=sharing)
- [Detecting Sound](https://github.com/zevenrodriguez/PhysicalComputing-Wearables/blob/main/GeneralExamples/sound/soundinput.py)


### Accelerometer

[Adafruit LIS3DH Documentation](https://learn.adafruit.com/adafruit-lis3dh-triple-axis-accelerometer-breakout/python-circuitpython)

- [Video](https://drive.google.com/file/d/1ubHA9QLQYNfLO6Id7rcGrbymOy1dOWWy/view?usp=sharing)
- Examples
  - [Accelerometer Output](https://drive.google.com/file/d/10apYo8WkjVVps3-DMLtzoJ8zRXH05bf8/view?usp=sharing)
  - [Shake & Tap](https://drive.google.com/file/d/10tDcaJeTlKPOl36x6nIs6z2Sw0ALfTyO/view?usp=sharing)
- [Include LIS3DH Library](https://learn.adafruit.com/adafruit-lis3dh-triple-axis-accelerometer-breakout/python-circuitpython)
- [Include adafruit bus device](https://learn.adafruit.com/circuitpython-basics-i2c-and-spi/i2c-devices#i2cdevice-library-2837726)

### Other Built-In Sensors

- [CircuitPython Cap Touch](https://learn.adafruit.com/adafruit-circuit-playground-express/adafruit2-circuitpython-cap-touch)
- [CircuitPython Storage](https://learn.adafruit.com/adafruit-circuit-playground-express/circuitpython-storage)
- [Playground Light Sensor](https://learn.adafruit.com/adafruit-circuit-playground-express/playground-light-sensor)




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
## Digital and Analog Inputs and Outputs

This section covers the Circuit Playground Express's inputs and outputs: switches, buttons, digital and analog IO, PWM, and the built-in sensors.

### Working with the Slide Switch

```python
import board
import digitalio
import time

slide_switch = digitalio.DigitalInOut(board.SLIDE_SWITCH)
slide_switch.direction = digitalio.Direction.INPUT
slide_switch.pull = digitalio.Pull.UP

while True:
  #print(slide_switch.value)
  if(slide_switch.value == True):
          print("Slide True")
  else:
          print("Slide False")
  time.sleep(0.01)
```

## Intro to Digital IO

### Digital Output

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

### Digital Input

#### Basic Button

Recipe: Momentary button, 10k resistor, power, ground, signal wire.

```python
import time
import board
import digitalio
import neopixel

# BUTTON_A is an reference to the 2 buttons on the Circuit Python Express
switch = digitalio.DigitalInOut(board.BUTTON_A)
switch.direction = digitalio.Direction.INPUT

# pull controls the electrical behavoir of the pin
# The standard Pull.DOWN as electricity flows through the pin, switch.value = False(LOW), When the button is pressed, switch.value = True(HIGH)
switch.pull = digitalio.Pull.DOWN
# Pull.UP inverses the behavior and enables the built in resistor

pixels = neopixel.NeoPixel(board.NEOPIXEL, 10, brightness=0.1, auto_write=False)

while True:
        # str() converts variable output into string
        # When adding string + string you get a sentence
        # string + number, string + bool, string + variable wont work
        print("Current switch value: " + str(switch.value))
        if switch.value == True:
              pixels.fill((0,255,0))
              pixels.show()
        else:
              pixels.fill((0,0,0))
              pixels.show()

        time.sleep(0.01)  # debounce delay
```

![Button wiring](images/img-051.png)

### Modes - modes.py

This example allows you to use the button to activate different states. As you click the button, we keep track of when the user presses and releases by using the `wasPressed` variable - set to `True` when pressed, and reset when released so we're ready for the next press. Every time we detect a click, we increment the `mode` variable by 1. We then use `if`/`elif`/`else` to decide what should happen for each mode.

```python
import time
import board
import digitalio

# BUTTON_A is an reference to the 2 buttons on the Circuit Python Express
switch = digitalio.DigitalInOut(board.BUTTON_A)
switch.direction = digitalio.Direction.INPUT

# pull controls the electrical behavoir of the pin
# The standard Pull.DOWN as electricity flows through the pin, switch.value = False(LOW), When the button is pressed, switch.value = True(HIGH)
switch.pull = digitalio.Pull.DOWN

wasPressed = False # Keeps track of the last time button was pressed
mode = 0

while True:
        print("Current Mode: " + str(mode))
        # print("Current switch value: " + str(switch.value))
        if switch.value == True:
            wasPressed = True # Keeps track that the button is pressed
        else:
            # This is the state when the button is de-pressed
            # Check if the button was pressed in the past
            if wasPressed == True:
                wasPressed = False # Resets the variable for next time the button is pressed
                mode = mode + 1 # Change the mode

        if mode == 0:
              print("You are in mode 0")
        elif mode == 1:
              print("You are in mode 1")
        elif mode == 2:
              print("You are in mode 2")
        else:
              print("Back to mode 0")
              mode = 0

        time.sleep(0.01)  # debounce delay
```


## Intro to Analog In Out

[Adafruit Digital In/Out documentation](https://learn.adafruit.com/adafruit-circuit-playground-express/circuitpython-digital-in-out)

### Analog In

Recipes:

- Potentiometer: potentiometer, power, ground, signal wire
- 2-wire analog sensor (photocell, phototransistor, thermistor): sensor, power, ground, 10k resistor, signal wire

```python
import time
import board
import analogio

analogin = analogio.AnalogIn(board.A1)

while True:
        potVoltage = analogin.value
        #potVoltage = (analogin.value * 3.3) /65536
        print("Analog Voltage:" + str(potVoltage))
        time.sleep(0.1)
```

##### Potentiometer

![Potentiometer wiring](images/img-052.png)

##### 2-Wire Analog Sensor

![2-wire analog sensor wiring](images/img-053.png)

### Analog Out

Recipe: LED or piezo, 220 ohm resistor, signal wire, ground.

On the M-series boards, pin A0 can generate a true analog signal.

```python
import time
import board
import analogio

analogin = analogio.AnalogIn(board.A1)
analog_out = analogio.AnalogOut(board.A0)

while True:
        potVoltage = analogin.value
        analog_out.value = potVoltage
        #potVoltage = (analogin.value * 3.3) /65536
        print("Analog Voltage:" + str(potVoltage))
        time.sleep(0.1)
```

## Analog and PWM

On the M-series boards, pin A0 can generate a true analog signal. On the other pins, you can output a digital signal that mimics an analog signal, called PWM, or Pulse Width Modulation.

![Analog vs digital signal](images/img-054.png)

### PWM - Pulse Width Modulation

A PWM signal is a digital square wave where the frequency is constant, but the fraction of time the signal is on (the duty cycle) can be varied between 0 and 100%.

```python
pwm = pwmio.PWMOut(board.D13, duty_cycle=0, frequency=440, variable_frequency=True)
```

- `pin` (Pin) - The pin to output to
- `duty_cycle` (int) - The fraction of each pulse which is high (16-bit)
- `frequency` (int) - The target frequency in Hertz (32-bit)
- `variable_frequency` (bool) - True if the frequency will change over time (used for tones)

#### Code - PWM LED Fade Up

```python
"""CircuitPython Essentials: PWM with Fixed Frequency example."""
import time
import board
import pwmio

# LED setup for most CircuitPython boards:
led = pwmio.PWMOut(board.D13, frequency=5000, duty_cycle=0)

curValue = 0

while True:
        curValue = curValue + 64
        if (curValue >=65536):
              curValue = 0
        led.duty_cycle = curValue
        print("PWM Out:" + str(curValue))
        time.sleep(0.1)
```

![PWM duty cycle](images/img-055.png)

#### Code - Basic PWM Tone

```python
"""CircuitPython Essentials PWM with variable frequency piezo example"""
import time
import board
import pwmio

# For the M0 boards:
piezo = pwmio.PWMOut(board.A2, duty_cycle=0, frequency=440, variable_frequency=True)

melody = (262, 294, 330, 349, 392, 440, 494, 523)
note_index = 0
start_time = time.monotonic()
interval = 0
playing = False

while True:
    if time.monotonic() - start_time > interval:
        playing = not playing
        if playing:
            piezo.frequency = melody[note_index]
            piezo.duty_cycle = 65535 // 2
            note_index = (note_index + 1) % len(melody)
            interval = 0.25
        else:
            piezo.duty_cycle = 0
            interval = 0.5 if note_index == 0 else 0.05

        start_time = time.monotonic()
```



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

