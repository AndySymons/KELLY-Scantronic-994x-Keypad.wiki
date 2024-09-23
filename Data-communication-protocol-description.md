Derived by reverse-engineering a sample 9940 

## The physical layer

The keypad is connected to the controller with four alarm wires, two for power and two for data. 

#### Control unit connection bus: 
| Name       | Used For                         | 
| ----       | --------                         |
| 0V         | DC power ground                  |
| 12V        | DC power supply                  |
| Data       | Data signal                      |
| CLK        | Clock signal                     |

The installation manual says up to four keypads may be connected on one bus in parallel or star formation. Maximum distance from the controller is 200m. The distance is achieved by signals of 12V amplitude and transmitted at just 2 KHz. The data lines are presumably pulled to 12V when idle and pulled down when in use. 
It is already clear from the bus connections that a synchronous serial data protocol is used with shared bidirectional data. 
Analysis with a two-channel storage display oscilloscope confirms that it is similar to i2c. 
1. Both lines are high when idle 
1. The controller initiates a transmission by holding the data line low for 5ms. 
2. A byte of data is transmitted by setting the data line appropriately for each bit (low = 0 and high = 1) on the up change of the clock. (Unlike I2C the state is not reverted within the clock pulse 
2. Unlike I2C, there is no ACK bit 
2. After the first byte, the data line is held low to indicate that another byte follows. 
2. After three bytes, the clock and data lines go high 

## The data link layer
Data is sent in packages with 
1. address byte
1. data bytes 
1. checksum 

Further details to follow

## Messages 
To be defined



---
If you find any of the ideas in this repository useful, please [Buy Me a Coffee](https://buymeacoffee.com/andysymons)


