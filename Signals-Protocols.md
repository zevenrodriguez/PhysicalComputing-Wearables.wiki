This page covers how microcontrollers communicate - with each other, with sensors, and with your computer.

## Protocol

A system of rules that allow two or more entities of a communications system to transmit information via any kind of variation of a physical quantity. The protocol defines the rules, syntax, semantics and synchronization of communication and possible error recovery methods. Protocols may be implemented by hardware, software, or a combination of both.

[Communication Protocol - Wikipedia](https://en.wikipedia.org/wiki/Communication_protocol)

## Serial Communication

Sending data one bit at a time.

[ASCII Table](https://www.asciitable.com/)

![Serial port](images/img-011.png)

![USB connector types](images/img-012.png)

## Serial Bus

Many communication systems were generally designed to connect two integrated circuits on the same printed circuit board, connected by signal traces on that board (rather than external cables). Integrated circuits are more expensive when they have more pins. To reduce the number of pins in a package, many ICs use a serial bus to transfer data when speed is not important. Some examples of such low-cost serial buses include RS-232, SPI, I²C, UNI/O, 1-Wire and PCI Express.

- [CAN](https://en.wikipedia.org/wiki/CAN_bus) - Control Area Network Vehicle Bus
- [DMX512](https://en.wikipedia.org/wiki/DMX512) - control of theatrical lighting
- [Ethernet](https://en.wikipedia.org/wiki/Ethernet)
- [FireWire](https://en.wikipedia.org/wiki/FireWire)
- [I²C](https://en.wikipedia.org/wiki/I%C2%B2C) - multidrop serial bus
- [MIDI](https://en.wikipedia.org/wiki/MIDI) - control of electronic musical instruments
- [Morse code](https://en.wikipedia.org/wiki/Morse_code) [telegraphy](https://en.wikipedia.org/wiki/Telegraphy)
- [PCI Express](https://en.wikipedia.org/wiki/PCI_Express)
- [RS-232](https://en.wikipedia.org/wiki/RS-232) (low-speed, implemented by [serial ports](https://en.wikipedia.org/wiki/Serial_port))
- [Serial ATA](https://en.wikipedia.org/wiki/Serial_ATA)
- [SPI](https://en.wikipedia.org/wiki/Serial_Peripheral_Interface_Bus)
- [Universal Serial Bus](https://en.wikipedia.org/wiki/Universal_Serial_Bus) - for connecting peripherals to computers
- [1-Wire](https://en.wikipedia.org/wiki/1-Wire) - multidrop serial bus

[Serial Communication - Wikipedia](https://en.wikipedia.org/wiki/Serial_communication)

## HID (Human Interface Device)

A type of computer device usually used by humans that takes input from humans and gives output to humans.

- [Keyboard](https://drive.google.com/file/d/14uJP0vOMHU9GdydAf0YPfgxQOwj5Zozs/view?usp=sharing)
- [Mouse](https://drive.google.com/file/d/17J8gRmuiLCSkrvzKvhYS_eAbxj4f9hoa/view?usp=sharing)

## Integrating with Other Software

### Working with Unity

- [Import unitypackage](https://drive.google.com/file/d/1fi5gDRD20yZyeFxkt_IKmUQmzsRi9C7J/view?usp=sharing)
- [Python examples](https://drive.google.com/drive/folders/11QQ_CRRSTilKCT_X0h2i3Wfe-O8fPnAS?usp=sharing)
- Or install Ardity - [https://ardity.dwilches.com/](https://ardity.dwilches.com/)

![Unity package import](images/img-058.png)

Download, then import.

![Unity import](images/img-059.png)

![Serial port list](images/img-061.png)

![Serial port list](images/img-062.png)

![Serial port list](images/img-063.png)

On a Mac, type `ls /dev/cu.*` or `ls /dev/tty.*` and look for one that says `usbmodem`.

### Firmata

[Firmata](https://github.com/firmata/arduino) is a protocol for talking to and controlling Arduino-compatible boards. By programming Circuit Playground with a special Firmata sketch you can control it from Python and other code running on your computer. This greatly reduces the barrier to entry when learning programming and hardware. Just plug Circuit Playground into your computer and start writing Python and other code to control its hardware!

[Firmata Example Python Code - Adafruit](https://learn.adafruit.com/circuit-playground-firmata/example-python-code)

## Related Pages

- [[Input-Scripts]] - the sensors and inputs generating this data
- [[Programming-Logic]] - the language used to write this code
