Welcome to the UpcyclingPOS wiki!

more is coming soon...

This project describes the use of legacy __Vacuum-Fluorescent-Displays__ (VFD) and __receipt printers__ for new artwork (e.g. steampunk) and stylish computer/server add-ons.

In the wiki-pages you find the technical description to __connect__ and __power__ the devices as well as the needed __escape-sequences__ to control them.

You also find here example __source code__ for __PC__ and __Raspberry Pi__ to communicate with this devices.

### Common for VFDs

* Most displays have 2 lines with 20 characters each (__20x2__). There are also displays with 4 lines but they are very rare.
* Most displays are powered by a single __12 volt__ power supply. Some accept up to 24 volt. Some are build only for 5 volt.
* Most displays use a serial port with __RS232__ (V24) level signals for communication.
* Many use communication settings __9600 baud 8N1__. Also 19200 and 38400 baud is used. This can often set up by DIP-switch or jumpers.
* Most displays accept directly __ASCII/ANSI__ code to show a character. A typical code pages are __[437](https://en.wikipedia.org/wiki/Code_page_437)__ and __[858](https://en.wikipedia.org/wiki/Code_page_858)__. Many can select other code page with DIP-switches
* Many displays use escape sequences according to EPSON __ESC/POS__. There are about 10 other 'standards' available. In some displays the emulation can be set by DIP-switches.
* 

### Common for receipt printers
* Most printers are powered by a __24 volt__ power supply.
* Many printers use a Hosiden-plug with 3 pins. 

### Exceptions

* IBM-displays use RS485 and a proprietary protocol. (If someone have the specs, let me now)
* 

### Specialties

* __HP__-displays use 5 volt
* Some displays are availible with a __USB__-connector. Most of them needs a proprietary driver for legacy Windows versions. Some use internally a FTDI-chip (USB to serial converter) which can be used in Windows 10 and Linux (Raspberry Pi). Some use an older Prolific-chip (PL2303) which is not longer supported by Windows 10.


at work...