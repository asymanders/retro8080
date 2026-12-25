# retro8080
An 8080 based retrocomputer

Work in progress with details shared at Hackaday.IO: https://hackaday.io/projects/hacker/1368582

The 8080 is not an easy 8 bitter, even from a retro-computing perspective. It requires two 0-12V swing non-overlapping clocks that comply with various timing requirements. It also requires three supply voltages, and for all practical purposes, extra circuitry to obtain basic control signals from the databus. 

Intel created the 8224 clock generator and 8228 system controller IC’s to perform those functions, but they are difficult to source and can be replaced by 74-series components.

The design has borrowed ideas from Intel’s 8080 databook and the Altair 8800, and even consulted the circuit design of the Taito Space-invaders machine. 

Features:

* Single board 8080 computer with RAM, ROM, UART, CPU, clock, and power management.
* Two serial ports, one RS232 and the other for a TTL serial module
* Double sided PCB 100x160mm to keep cost down
* Voltage converter module to keep the input voltage to 12V
* Extendable via bus interface
* 3.072MHz CPU clock
