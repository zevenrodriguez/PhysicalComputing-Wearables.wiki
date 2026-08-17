This page walks through flashing your Circuit Playground Express, installing an editor, and getting your first program running.

## Getting Started with Circuit Playground Express

[Adafruit Circuit Playground Express Getting Started](https://learn.adafruit.com/adafruit-circuit-playground-express/circuitpython-quickstart)

1. When you first plug-in the board
2. Double click the reset button to put the board in bootloader mode
   1. Bootloader mode: sets the Circuit Playground Express' programming language
3. The `CPLAYBOOT` drive loads
4. [Download the latest Circuit Python Release](https://circuitpython.org/board/circuitplayground_express/)
5. Drag the `.uf2` file onto the `CPLAYBOOT` drive
   1. This flashes the bootloader
6. `CPLAYBOOT` => `CIRCUITPY`
7. This lets the Circuit Playground Express be programmed with the Python programming language
8. The Circuit Playground Express drive contains:
   1. `code.py` - the main program file the Express runs
   2. `/lib` folder - add files and folders here to access the Circuit Playground Express's sensors and peripherals

![Circuit Playground Express drives](images/img-013.png)

### Resources

- [Welcome to CircuitPython](https://learn.adafruit.com/welcome-to-circuitpython)
- [https://circuitpython.org/](https://circuitpython.org/)

## Getting Started with Python

- [Install Mu Editor](https://codewith.mu/en/)
- You can also use [Visual Studio Code](https://code.visualstudio.com/docs/languages/python)
- [https://www.python.org/](https://www.python.org/)
- [https://www.learnpython.org/](https://www.learnpython.org/) (Great interactive tutorials)
- [Circuit Python Built-in](https://learn.adafruit.com/circuitpython-essentials/circuitpython-built-ins)

## Getting Started with Code

- [Circuit Playground Express Documentation and Examples](https://learn.adafruit.com/adafruit-circuit-playground-express/circuitpython-playground)
- [Circuit Python Core Modules](https://circuitpython.readthedocs.io/en/6.0.x/shared-bindings/index.html)

## Adding Libraries

Current Adafruit libraries can be downloaded here: [https://circuitpython.org/libraries](https://circuitpython.org/libraries). Download the version that matches the version of CircuitPython you are running. Library files should be placed in the `lib` folder on your `CIRCUITPY` drive.

![Adding a library to the lib folder](images/img-015.png)

## Related Pages

- [[Hardware-Overview]] - specs of the board you just flashed
- [[Programming-Logic]] - understanding the anatomy of a CircuitPython script
- [[Input-Scripts]] - your first inputs (buttons, switches, sensors)
