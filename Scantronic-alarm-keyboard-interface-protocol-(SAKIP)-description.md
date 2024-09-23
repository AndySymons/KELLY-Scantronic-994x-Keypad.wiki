# Scantronic alarm keyboard interface protocol (SAKIP) description

I do not know the Scantronic name for this protocol, but I have dubbed it SAKIP (Scantronic alarm keyboard interface protocol). 

This description was largely derived by reverse-engineering a sample 9940 connected to a sample 9651 alarm system, using a Tektronic TDS 1001 two-channel digital storage oscilloscope, a generic 8-channel logic anaylzer (only four used) connected with [my own intercept circuit](https://github.com/AndySymons/KELLY-Scantronic-994x-Keypad/wiki/Bus-intercept-hardware-and-logic-analyzer-connection, and SigRok PulseView software running on an Apple iMac. 

I am very grateful for the help of GitHub user [Remy the Little Chef](https://github.com/little-chef) who provided valuable [information on this protocol](https://github.com/little-chef/ScantronicAlarmRemoteControl/blob/main/docs/Protocol.md). 


## The physical layer

The keypad is connected to the controller with four alarm wires, two for power and two for data. 

#### Control unit connection bus: 
| Name       | Used For                         | 
| ----       | --------                         |
| 0V         | DC power ground                  |
| 12V        | DC power supply                  |
| Data       | Data signal                      |
| CLK        | Clock signal                     |

The installation manual says up to four keypads may be connected on one bus in parallel or star formation. Maximum distance from the controller is 200m. 

The distance is achieved by signals of 12-15V amplitude and transmitted at just 2 KHz. Both lines are pulled to 12V when idle and pulled down when in use. 

It is already clear from the bus connections that a synchronous serial data protocol is used with shared bidirectional data. 
Analysis with a two-channel storage display oscilloscope confirms that it is similar to i2c. 

1. Both lines are high when idle  

1. The controller initiates a transmission by holding the data line low for 5ms. 
2. A byte of data is transmitted by setting the data line appropriately for each bit (low = 0 and high = 1) on the up change of the clock. (Unlike I2C the state is not reverted within the clock pulse 
2. Unlike I2C, there is no ACK bit 
2. After the first byte, the data line is held low to indicate that another byte follows. 
2. After three bytes, the clock and data lines go high 

## The data link layer

With an oscilloscope I can see that Scantronic 9940 Keypad uses a serial protocol a little like I2C but without the ACK bit and running at just 2kHz. It runs at Vcc voltage levels -- nominally 12V but more like 14V on my sample alarm controller using the original power supply (that makes sense because there is a 12V backup battery, which would go up to about 14.8V). 


Data is sent in packages with 
1. address byte
1. data bytes 
1. checksum 

Further details to follow

## Messages 
To be defined



---
If you find any of the ideas in this repository useful, please [Buy Me a Coffee](https://buymeacoffee.com/andysymons)


