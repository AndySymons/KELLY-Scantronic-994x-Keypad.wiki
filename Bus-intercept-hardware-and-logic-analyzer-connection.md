# Bus intercept hardware and logic analyzer connection

## Line intercept circuit
In order to analyse the data comm protocol in detail I need to be able to separate the Tx and Rx directions of both channels, clock and data.   
My first idea was to connect two line drivers back-to-back and have one of them be the optocoupler version with separate Tx and Rx. This failed because 
- when the line drivers are connected back-to-back, the special logic levels that prevent feedback and bus lockup also ensure that the signal output of one (Sx, Sy) is not recognised as input by the other (Sx, Sy) -- so signals are not propagated.
- altough Tx and Rx are apparently separated, this circuit does not prevent the output being recognised and fed back as input, so is of little use. 

The design finally adopted is a special combination of two P82B96 chips connected one after the other. Inputs and outputs all use Vcc=15V*. 

![Screenshot 2024-09-22 at 17 04 30](https://github.com/user-attachments/assets/d588116c-8920-48d3-b698-66e6e721f15f)

I assembled these on one board complete with pullup resistors, voltage dividers to provide 3V3 signal levels to the logic analyzer, and a 10-pin box header to connect directly to the logic analyzer interface with a ribbon cable rather than fiddly probes etc. 
I also included plenty of Test Point eyelets to easily connect an osclloscope or voltmeter. 

![KELLY (1)](https://github.com/user-attachments/assets/32bd6646-ba2a-4abf-a10d-ae858b08e086)

- *Note: an alternative design would be to pull up the four logic analyzer sample lines - Tx, Rx, Ty, and Ry - to a 3V3 power supply, but I found it simpler to use four potentiometers as voltage dividers rather than add a power regulator to my board.

## Ph1 Step 6: Logic analyzer setup
I use a generic unbranded Chinese 8-channel logic analyzer interface together with the Sigrok Pulseview (free) software running on an iMac. 
I use channels 0, 2, 4 and 6 simply because these are the easiet to wire up on a prototype board. (Ch 1 is linked to Ch 0, 3 to 2, 5 to 4, and 7 to 6 for the same reason, but the odd channels are not used). 

Initial results confirm the first oscilloscope tests. Data is transmitted in 8-bit packets with no ACK. Lines are normally high. The data line is pulled down to start a new package. 
The clock appears to always come from the controller - so far I have not seen any signal on the Clock Rx channel.

![Screenshot 2024-09-22 at 17 20 21](https://github.com/user-attachments/assets/def8c75b-b798-4314-8d5a-d338cee4f151)

My "reverse-engineering workbench" now looks like this ... 

![KELLY reverse-engineering workbench](https://github.com/user-attachments/assets/1bfcd246-55ab-4a1b-8762-9dd195511a62)



---
If you find any of the ideas in this repository useful, please [Buy Me a Coffee](https://buymeacoffee.com/andysymons)


