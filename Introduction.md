**NEW PROJECT -- IN PROGRESS**

The Scantronic 9940 and 9941 are wired keypads originally designed to work with the Scantronic 9853, 9851, 9752, 9751 and 9651 alarm system control units. The only difference is that the 9940 keypad has a proximity tag reader coil fitted inside the case, the 9941 does not.

![005000369](https://github.com/AndySymons/Scantronic-9940-Keypad/assets/14819812/1eecd1fe-11e8-4be0-871a-f0ff1330f110)

## The Scantronic 9940 and 9941 Keypad features 
The Scantronic 9940 and 9941 both have: 
- A 16-character by 2-line backlit LCD display
- Four buttons under the display labelled A to D (used to set the alarm level)
- Individual LED lights behind these buttons 
- Three LED lights to the left of the display, with exclamation, spanner, and wavy line icons  
- A 12-key numeric keypad with numbers 0 to 9 plus Tick and Cross buttons 
- A tamper detection microswitch on the back 

Dimensions 115 x 115 x 24 mm (with the flap closed)

## Project design aims

The purpose of this project is to make Scantronic 9940 and 9941 usable in Home Assistant with the aid of ESPHome. The keypad could be used stand-alone by connecting it to an ESP32 or ESP8266 processor with ESPHome installed, and connecting to Home Assistant via WiFi or Ethernet. 
In my case, I am integrating it into a project to replace a Scantronic 9651 alarm control board with an ESPHome board that provides and interface to all existing inputs (wired sensors and tamper circuits) and outputs (for alarms etc).

There is no schematic available, so the first phase of this project is reverse-engineering a sample 9940 keypad connected to a 9651 alarm controller bought on eBay.

#### Requirements
1. The keypad should present to Home Assistant in a way compatible with the inbuilt Alarm control system, or with Alarmo. 
2. The LCD display should present to Home Assistant as a standard Display component 
2. The tag reader should present to Home Assistant in a standard way, for use with tag Manager (9940 only) 
3. Any remaining features should present to Home Assistant as entities in the standard domains, such as binary_sensor, switch or light.

#### Expected deliverables 

Subject to further experimentation and design, this project will produce
1. The schematic for a tested hardware interface between an ESP32 processor and the Scantronic 9940 and 9941 Keypad four-wire bus 
2. An external component for ESPHome that contains the C++ code for the communications protocol, configurable in a way similar to i2c. 
3. A Home Assistant integration to translate the ESPHome variables into HA Alarm and Alarmo compatible entities and ensure the availability of extra features of the Scantronic 9940 and 9941 such as the LCD display and LEDs.

## Appendix -- Scantronic 9940 and 9941 connection terminals

#### Control unit connection bus: 
| Name       | Used For                         | 
| ----       | --------                         |
| 0V         | DC power ground                  |
| 12V        | DC power supply                  |
| Data       | Data signal                      |
| CLK        | Clock signal                     |

#### Other connections 
| Name       | Used For                         | 
| ----       | --------                         |
| Panic      | External wired PA button         | 
| Ext Tamper | External tamper switch or wiring | 
| ET         | Exit Terminate button            | 
