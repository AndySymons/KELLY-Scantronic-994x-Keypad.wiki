# Bus interface (line driver) hardware

## Bus interface chip options considered
The initial inspection indicates that I will need a bus interface to convert between 3V3 logic levels and the 12-15V required for the long line. 
there are several around, but the one that best meets the present need is the **P82B96 dual bus interface**. One chip has two channels (clock and data) with both directions (Tx and Rx). It works up to 18V and down to 2V. The oututs are open-collector, so can be pulled up to any voltage within the permitted range.
To prevent an output being fed back as an input, and thus locking the bus, non-standard logic levels are used. In brief, the output low level at Sx or Sy is higher than the input low level -- so an output from the chip is not seen as an input, though it will be recognised by 3V3 processors. For full details see the [datasheet](https://www.ti.com/lit/ds/symlink/p82b96.pdf?ts=1726919386924&ref_url=https%253A%252F%252Fwww.google.com%252F).  

## Prototype bus interfaces 
I built two experimental line drivers with P82B96 bus interface chips, both based on the [Philips application note AN460](https://www.mikrocontroller.net/attachment/13528/AN460_P82B96.pdf).

### 1 Simple version
The first is a simple version with only clamping and flyback diodes added. 

![Screenshot 2024-09-22 at 15 47 51](https://github.com/user-attachments/assets/20bc9726-3a80-4c4e-b56a-5b894c37c9b1)

The circuit is based on the [Philips application note AN460](https://www.mikrocontroller.net/attachment/13528/AN460_P82B96.pdf) fig 7, for a 15 volt Vcc. I do not include any 3V3 pullup resistors because I assume that I will use a microprocessor with internal pullup resistors.

I built one on a prototype board for testing... 

![KELLY simple line driver prototype](https://github.com/user-attachments/assets/3f0cc24d-a72e-408e-a4e8-a658448bc983)

I cannot use it in earnest until I know more about the data protocol, so to test it, I simply connected it in parallel with the Scantronic 9651 controller and 9940 keypad. 
In place of a microprocessor, I connected the driver to a breadboard wth a 3V3 power supply and 10k pullup resistors. I connected those signals to an oscilloscope.   

![KELLY simple test driver test setup](https://github.com/user-attachments/assets/83a461d6-6636-41be-a8c3-2052d79b886f)

It worked fine. 

### 2 Optocoupler version 
I also built a version with optocouplers.  

![Screenshot 2024-09-22 at 16 00 40](https://github.com/user-attachments/assets/247ba720-902e-41af-a131-525ad92fbd4c)

The circuit is based on the [Philips application note AN460](https://www.mikrocontroller.net/attachment/13528/AN460_P82B96.pdf) fig 4, adapted to a 15 volt Vcc. I do not include 3V3 pullup resistors because I assume that I will use a microprocessor with internal pullup resistors. 

For optocouplers I used four PC817s (in one 16-pin DIP socket). These are adequate for this low frequency application. 
* Note: I do not know why R5 is connected to R4 in the application note, and it does not explain. I made a second variant with all pullups connected directly to Vcc and that works fine. 

![KELLY](https://github.com/user-attachments/assets/977f0181-25e2-4ec7-9935-31a9c2f2fc13)

Either bus interface  circuit can be used in the final solution -- I will make up my mind after playing with them for a while. 
The optocoupler solution appears more robust, but takes up more board space and decoupling is not necessary because the keypad is powered by the controller, so Vcc and Ground are shared anyway.



---
If you find any of the ideas in this repository useful, please [Buy Me a Coffee](https://buymeacoffee.com/andysymons)


