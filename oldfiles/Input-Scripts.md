This page covers the Circuit Playground Express's inputs and outputs: switches, buttons, digital and analog IO, PWM, and the built-in sensors.

## Working with the Slide Switch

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

#### Blink With Delay - blinkWithDelay.py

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

#### Basic Button - buttonwithled.py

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

### Adding Your Animations

To add your animations, put them in a function so `mode` can call into them.

```python
import time
import board
import digitalio
import neopixel

# LED setup.
led = digitalio.DigitalInOut(board.D13)
led.direction = digitalio.Direction.OUTPUT

# BUTTON_A is an reference to the 2 buttons on the Circuit Python Express
switch = digitalio.DigitalInOut(board.BUTTON_A)
switch.direction = digitalio.Direction.INPUT

# pull controls the electrical behavoir of the pin
# The standard Pull.DOWN as electricity flows through the pin, switch.value = False(LOW), When the button is pressed, switch.value = True(HIGH)
switch.pull = digitalio.Pull.DOWN

wasPressed = False # Keeps track of the last time button was pressed
mode = 0

flipflop = False
startTime = time.monotonic() # Starts counting when the program runs
interval = 1.0 #increase or decrease to speed up or slow down blink

pixels = neopixel.NeoPixel(board.NEOPIXEL, 10, brightness=0.1, auto_write=False)

def animation1():
    # tell your function these variables exists already
    global startTime, interval, flipflop, pixels
    if time.monotonic() - startTime > interval:
        startTime = time.monotonic() #when the timer goes off save a timestamp of when that happened
        # check the value of flipflop, if flipflop equals true or false, set flipflop to the oposite value, this will ensure it flips between the 2 colors
        if flipflop == False:
            pixels.fill((0,255,0))
            flipflop = True
        else:
            pixels.fill((255,200,0))
            flipflop = False
        pixels.show()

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
        led.value = False
        pixels.fill((0,0,0))
        pixels.show()
    elif mode == 1:
        led.value = True
        pixels.fill((255,255,255))
        pixels.show()
    elif mode == 2:
        #animation
        animation1()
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

[The Secrets of Arduino PWM](https://www.arduino.cc/en/pmwiki.php?n=Tutorial/SecretsOfArduinoPWM)

#### Code - Basic PWM Tone

```python
"""CircuitPython Essentials PWM with variable frequency piezo example"""
import time
import board
import pwmio

# For the M0 boards:
piezo = pwmio.PWMOut(board.A2, duty_cycle=0, frequency=440, variable_frequency=True)

while True:
        for f in (262, 294, 330, 349, 392, 440, 494, 523):
              piezo.frequency = f
              piezo.duty_cycle = 65535 // 2  # On 50%
              # number // number integer division
              time.sleep(0.25)  # On for 1/4 second
              piezo.duty_cycle = 0  # Off
              time.sleep(0.05)  # Pause between notes
        time.sleep(0.5)
```

## Advanced Sensors

- [Circuit Playground Express Sensor Guide](https://learn.adafruit.com/adafruit-circuit-playground-express)
- [Circuit Python Libraries](https://circuitpython.org/libraries)
- [Basic Component Overview Video](https://drive.google.com/file/d/1uuAidg_ZTXW-95NKnWk5GawGqTOcT-VX/view?usp=sharing)

### Sound

- [Beeps and Boops](https://drive.google.com/file/d/10W9Tr1mUu7hwwg_kaA1Pyoe5LAtUudUi/view?usp=sharing)
- [Beeps and Boops Through Built-In Speaker](https://drive.google.com/file/d/1onUv8Uq7ryfOcGj0xvy6LkWsjYj0kS_t/view?usp=sharing)
- [Playing Audio](https://drive.google.com/file/d/1cvsMk6tsM6eG-zwe650Tx-CU8OUey3Xl/view?usp=drive_link)
- [Sound and Time](https://drive.google.com/file/d/1pRFZ0ZsK1yCzZY6iMkbSM8oBsu33mR59/view?usp=sharing)
- [Detecting Sound](https://drive.google.com/file/d/10slVphYlHZ2PvcRjyCHQG2yZtWwj0iOq/view?usp=sharing)
  - [Sound Input Video](https://drive.google.com/file/d/1un9lY5mEz-ML8RlR7um9Ydf9CoZOj78V/view?usp=sharing)
- [Sound files](https://drive.google.com/drive/folders/13BtoZeUtRYkjVpLDPFk248o-bqEEqRke?usp=sharing)
- [Preparing sound files](https://learn.adafruit.com/microcontroller-compatible-audio-file-conversion)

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

Servo motors are also driven with a PWM signal - see [[Motors]] for servo wiring and code.

## Related Pages

- [[Neopixel-Guides]] - combine these inputs with NeoPixel animations
- [[Electronics-Basics]] - the components behind these circuits
- [[Motors]] - servo motors use PWM signals like the ones on this page
- [[Signals-Protocols]] - communicating with other devices over serial/HID
