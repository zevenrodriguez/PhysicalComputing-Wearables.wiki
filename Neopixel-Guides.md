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

## Related Pages

- [[Input-Scripts]] - combine Neopixels with buttons, switches, and sensors
- [[Programming-Logic]] - the anatomy of a CircuitPython script
