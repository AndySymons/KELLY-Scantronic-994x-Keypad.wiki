-- WORK IN PROGRESS -- 

## Introduction
 
Sigrok provides a number of pages, but for me they dive too quickly into the detail without giving me any context. They say HOW to do something before you know WHAT to do! I therefore wasted a lot of time on trial-and error.

The Sigrok documents I am aware of are: 
* [Binaries and Distribution Packages](https://sigrok.org/wiki/Downloads#Binaries_and_distribution_packages)
* [How To guide (to writing a Protocol decoder)](https://sigrok.org/wiki/Protocol_decoder_HOWTO)
* [Protocol Decoder API](https://sigrok.org/wiki/Protocol_decoder_API)
* [Protocol Decoder API Queries](https://sigrok.org/wiki/Protocol_decoder_API/Queries)
* [Sigrok-CLI (Installation and User Guide)](https://sigrok.org/wiki/Sigrok-cli)
   
The following is the introduction to this subject that I would have liked to have had before I started!  

## The apps 

The Sigrok apps perform as logic analyzers, in conjunction with suitable hardware (not discussed here). 
There are two instances: 
1. **PulseView** is the graphic UI version that can analyze in near real time 
2. **Sigrok-CLI** embodies essentially the same program, but without the graphics and is designed to be run from a command line interface

For everyday use, PulseView is the attractive choice; however is has limited capabilities to debug a new development, so for development Sigrok-CLI is recommended. 

## PulseView initial setup 

1. Pulseview can conveniently be installed from a [binary download](https://sigrok.org/wiki/Downloads#Binaries_and_distribution_packages). Select the appropriate version for your system, install and open. 
1. The home screen is blank to start with. You first need to connect your Logic Analyzer hardware device, typically by a USB port on your computer. 
2. At the top of the home screen, click the button 'no device connected'. In the pop-up window 
     - select a driver from the list
     - search for devices
     - select your device 
     - click OK   
3. The home screen now shows blank data traces for each of the channels on your logic analyzer device. You can remove any unused channels by right clicking its name and selecting delete. You can change the name and colour of a channel by clicking on its name. 
4. If you press 'run' at top left you will see your first display of the analyzer channels

## Protocol Decoders (PDs) 

To provide more information about analyzed data, Sigrok provides a library of protocol decoders. To use one: 

1. Click the decoder icon at the top of the screen to open a window listing all available decoders. 
2. Double click on one that you think corresponds to your data. 
3. In the main window a line will be added below the data traces. Click on its name to the left of the window to assign the data channels to the decoder. Depending on the protocol, there may be other protocol-specific options. 

Each invoked decoder provides one, two or three lines of 'annotations' - short pieces of text under the data traces that identify the elements of the protocol.

## Decoder packaging 

Your PulseView installation includes a directory called _decoders_, whose location depends on the host system type: 
* MacOS: it is contained within the _pulseview.app_ package as _/Contents/share/libsigrokdecode/decoders_ *1 
* Linux: t.b.d. 
* Windows :t.b.d. 

*1 To view the package contents right-click on the _pulseview.app_ in Finder and select 'Show Package Contents'. 

The _decoders_ directory contains a sub-directory for each protocol: _ac97_, _ade77xx_, _adf435x_, _adns5020_, _am230x_, _amulet_ascii_, etc. 
 
Within each of those directories, there are two important files (as well as a cache folder that inserted by the system): 
* __init__.py
* pd.py

This setup follows the conventions of [Python Packaging](https://packaging.python.org/en/latest/). 
PulseView scans the whole _decoders_ directory when it starts up. It uses the contents of the short **__init__.py** file to provide text to the user interface. 

**pd.py** contains the actual decoder program, which is derived from the system class **sigrokdecode**.

When a protocol decoder is used, PulseView calls the routine _register_ in **pd.py** to collect further relevant details for the protocol such as what the channels are for, and what annotations will be provided. 

With this context, you can now read further about **__init__.py** and **pd.py** in the [How To guide (to writing a Protocol decoder)](https://sigrok.org/wiki/Protocol_decoder_HOWTO).

Read about the **register()** and other mandatory functions for every protocol, in [Protocol Decoder API](https://sigrok.org/wiki/Protocol_decoder_API)

## Setting up a Protocol Decoder development environment

You can make a new protocol by adding a folder to decoders and inserting the **__init__.py** and **pd.py** files. However, if it fails to register or encounters an error when running, PulseView only tells you that there is an error. It provides no detail, so is no use for debugging. For development, the CLI version of the app, **sigrok-cli**, should be used. This has further dependencies and there are more utilities available, for example for unit testing, so I recommend building an environment with everything it.
1. In your home directory (or wherever you want it) create a directory called e.g. _Sigrok_.
2. In the terminal app CLI navigate to that folder. 
3. Install and build **libserialport** using the building instructions relevant for your system; e.g. for Linux, they are [here](https://sigrok.org/wiki/Linux#libserialport). For other hosts see the list at [Building from source](https://sigrok.org/wiki/Building#Building_from_source). 
4. At the end of the build you will have created and navigated to a subdirectory of _Sigrok_ called _libserialport_. Sigrok beglects to remind you that you now need to navigate back to _Sigrok_ before proceeding to the next component.
5. Repeat steps 3 and 4 for each of the components 
     - libserialport
     - libsigrok
     - libsigrokdecode
     - sigrok-cli
     - PulseView
     - SmuView

At the end, you will have a complete system in your _Sigrok_ directory with a subdirectory for each of the components listed above. 

You can now test the pulseview app simply by typing

`$ pulseview`

It opens the GUI and you can proceed from there. 

More importantly for development is tp check _sigrok-cli_. Type  

`$ sigrok-cli -h`

You should get the help file. That proves the the app is installed correctly. 


## A suggested Protocol Decoder development set up 

### Folder structure 

You can of course put your development files wherever you like, but I found the following convenient: 

1. In my home folder (next to _Sigrok_) I created a test environment folder called in my case _SAKIP-testenv_. (SAKIP is the name of the protocal for which I am developing a decoder). 

2. Within that folder I have subfolders 
     - input-data : for sample data files that will be input to the decoder 
     - output-data : for data created by the decoder 
     - decoders : for your development code; emulating the _decoders_ file in the production system  

3. Within _decoders_, create a subfolder with the nae of your protocol -- in my case _sakip_. 

4. Within that directory put the files **__init__.py** and **pd.py** for your new decoder (as discussed above). 

5. I have further folders for notes, previous versions and so on. 

### Preparing to run the first _sigrok-cli_ test 

1. Sample some data using PulseView, then save it as a binary file into your _input_data_ folder with a suitable name, e.g. _sample1_. (By default PulseView does not add en extension but you can if you like).  

2. In the terminal CLI navigate to your _xxx-testenv_ folder. Then try the following command to check you can read the input file 
```
     $ sigrok-cli -i input-data/sample1 -I binary
``` 
     The output is a long binary listing in the terminal. 

3. If that is successful, we can try the new decoder. First we have to tell _sigrok-cli_ where it is: in the CLI, set the decoder environment variable to the path name of your test environment _decoders_ folder, in my case:
```
     $ export SIGROKDECODER_DIR=/home/andrewsymons/SAKIP-testenv/decoders
```

4. Now try adding the name of your decoder to the sigrok-cli call; in my case:
```
     $ sigrok-cli -i input-data/sample1 -I binary -P sakip
```

5. The output ıs sent by default to the terminal. If you want to save it, add an output file specifier to the command
```
     $ sigrok-cli -i input-data/sample1 -I binary -P sakip -o output-data/sample1_out
``` 
   
The full set of **sigrok-cli** commands is available via the CLI with `$ sigrok-cli -h` or on the [Sigrok-CLI](https://sigrok.org/wiki/Sigrok-cli) page in the section 'Manpage' (which has to be expanded to view).


--- 
If you find the ideas in this repository useful, please [Buy Me a Coffee](https://buymeacoffee.com/andysymons)
