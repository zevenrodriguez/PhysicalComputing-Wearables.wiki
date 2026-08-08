This page covers programming language concepts, Python, CircuitPython, and how a CircuitPython script is structured.

## Programming Microcontrollers

A programming language is a human readable/writable language used to write instructions for machines.

### Languages

#### Compiled

The language source code is translated by a computer and builds lower level machine instructions that a processor can read and execute. This compiling process is specific to the machine you're writing code for and needs to be rebuilt after every change.

Examples: C, C++, Rust, Go

#### Interpreted

These languages have a decoding layer that reads and executes the code line by line.

Examples: Javascript, Python, Ruby, PHP

- Pros: Not hardware specific, Portability
- Cons: Slower, Higher memory usage

## What is Python?

Python is an interpreted, high-level and general-purpose programming language. Python's design philosophy emphasizes code readability with its notable use of significant whitespace. Its language constructs and object-oriented approach aim to help programmers write clear, logical code for small and large-scale projects. Python is dynamically typed and garbage-collected. It supports multiple programming paradigms, including structured (particularly, procedural), object-oriented and functional programming. Python is often described as a "batteries included" language due to its comprehensive standard library. Python was created in the late 1980s, and first released in 1991, by Guido van Rossum as a successor to the ABC programming language.

*from Wikipedia*

## What is CircuitPython?

CircuitPython is a programming language designed to simplify experimenting and learning to code on low-cost microcontroller boards.

### Resources

- [https://circuitpython.org/](https://circuitpython.org/)
- [Boards](https://circuitpython.org/downloads)
- [CircuitPython Essentials](https://learn.adafruit.com/circuitpython-essentials/)

## Anatomy of Code

Every program is built up from a few core concepts:

![Variables, Functions, Class, and Library](images/img-201.png)

![Anatomy of a CircuitPython script](images/img-014.png)

*["De Brazza's Monkey"](https://www.flickr.com/photos/26811962@N05/14398780995) by [Steve Wilson](https://www.flickr.com/photos/26811962@N05) is licensed under [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/?ref=ccsearch&atype=rich)*

## code.py

Every CircuitPython board runs a file named `code.py` as its main program. A typical skeleton looks like this:

```python
# import libraries
import time # give access to time based values
import board # contains access to pins
import digitalio # lets you input and outputs digital pulses

# variables and setup

# Infinite Loop
while True:
    #Interaction code begins

    time.sleep(0.01) #slows down loop
```

## Related Pages

- [[Getting-Started]] - flashing CircuitPython and adding libraries
- [[Input-Scripts]] - your first real code, using buttons and switches
- [[Neopixel-Guides]] - controlling the onboard RGB LEDs
