Status at: 23 September 2024 



| No. | Product                      | Medium                   | Location                    | Status  | Notes                                       |
|-----|------------------------------|--------------------------|-----------------------------|---------|------------------------------------------------|
| 1.  | Design(s) for bus interface (line driver) hardware to connect the keypad(s) to an ESP32 procesessor | Schematic and prototype  | [On this Wiki](https://github.com/AndySymons/KELLY-Scantronic-994x-Keypad/wiki/2-Bus-interface-(line-driver)-hardware) | **Complete** | Two options available: with and without optocoupling  |
| 2.  | Design(s) for a 'bus intercept' circuit to connect to logic analyzer | Schematic and prototype | [On this Wiki](https://github.com/AndySymons/KELLY-Scantronic-994x-Keypad/wiki/3-Bus-intercept-hardware-and-logic-analyzer-connection) | **Complete** | |
| 3.  | Pulseview protocol decoder   | Python code              | On this Wiki | Pending | Might copy to Sigrok when complete, with the protocol description. |
| 4.  | Description of the protocol  | Wiki (text and diagrams) | [On this Wiki](https://github.com/AndySymons/KELLY-Scantronic-994x-Keypad/wiki/4-Scantronic-alarm-keyboard-interface-protocol-(SAKIP)-description) | Pending | Might copy to Sigrok when complete, with the protocol decoder.     |
| 5.  | An ESPHome Custom Device     | t.b.d. (as required by ESPHome) | On this Wiki | Future ||
| 6.  | HA keypad integration        | t.b.d. (as required by HA) | On this Wiki | Future | Should be compatible with the native [Manual Alarm](https://www.home-assistant.io/integrations/manual/) and with the [Alarmo add-on](https://github.com/nielsfaber/alarmo), if possible including A, B, C, D as buttons for selecting the arming level |
| 7.  | HA LCD display integration   | t.b.d. (as required by HA) | On this Wiki | Future | 
| 8.  | HA tag reader integration    | t.b.d. (as required by HA) | On this Wiki | Future | Model 9440 only. See [tag reader](https://www.home-assistant.io/integrations/tag/) | 
| 9.  | HA integration of remaining buttons and lights | t.b.d. (as required by HA) | On this Wiki | Future | Three LEDs and the backlights as lights. Tamper microswitch, panic button, external tamper and exit terminate switches as binary sensors | 



---
If you find any of the ideas in this repository useful, please [Buy Me a Coffee](https://buymeacoffee.com/andysymons)

