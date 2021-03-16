Welcome to the __Upcycling POS__ wiki!

This project describes the use of legacy __Vacuum-Fluorescent-Displays__ (VFD) and __receipt printers__ for new artwork (e.g. steampunk) and stylish computer/server add-ons.

In the wiki-pages you find the technical description to __connect__ and __power__ the devices as well as the needed __escape-sequences__ to control them.

You also find here example __source code__ for __PC__ and __Raspberry Pi__ to communicate with this devices.

> Note: no guarantee

### Common for VFDs

* Most displays have 2 lines with 20 characters each (__20x2__). There are also displays with 4 lines but they are very rare.
* Typical character heights are 5mm, 9mm and 12mm.
* Most displays are powered by a single __12 volt__ power supply. Some accept up to 24 volt. Some are build only for 5 volt.
* Most displays use a serial port with __RS232__ (V24) level signals for communication.
* Many use communication settings __9600 baud 8N1__. Also 19200 and 38400 baud are used. This can often set up by DIP-switch or jumpers.
* Most displays accept directly __ASCII/ANSI__ code to show a character. Typical code pages are __[437](https://en.wikipedia.org/wiki/Code_page_437)__ and __[858](https://en.wikipedia.org/wiki/Code_page_858)__. Many can select other code pages (language support) with DIP-switches
* Many displays use escape sequences according to EPSON __ESC/POS__ to clear display, set cursor, set line wrap and scrolling. There are about 10 other 'standards' available with different escape sequences. In some displays the emulation can be set by DIP-switches.
 

### Common for receipt printers
* Most printers are powered by a __24 volt__ power supply.
* Many printers use a Hosiden-plug with 3 pins. 

### Exceptions

* IBM-displays use RS485 and a proprietary protocol. (If someone have the specs, let me now)

### Specialties

* __HP__-displays use 5 volt
* Some displays are availible with a __USB__-connector. Most of them needs a proprietary driver for legacy Windows versions. Some use internally a FTDI-chip (USB to serial converter) which can be used in Windows 10 and Linux (Raspberry Pi). Some use an older Prolific-chip (PL2303) which is not longer supported by Windows 10.

---

# VFDs

### Technical details

|Display|Char. height|Specialities|
|-|-|-|
|[Fujitsu KD02906-1503 / Futaba M202LD12A](VFD_F_KD02906)|12mm|no ESC/POS|
|[EPSON DM-D110](VFD_E_D110)|5mm|
|[4POS CDV-60 EyeDISPLAY](VFD_4_CDV60)|5mm|
|[HP AP5000](VFD_H_AP5000)|10.5mm|15x16 dot matrix|
|[Siemens Nixdorf BA63](VFD_N_BA63)|9mm||
|[Jarltech / Glancetron 8034](VFD_J_8034)|5mm|
|[Bixolon BCD1100](VFD_B_BCD1100)|5mm|
|[PARTNER CD7220](VFD_P_CD7220)|9mm||
|[PARTNER CD6420](VFD_P_CD6420)|9mm|4 lines|

### Communication

[Escape Commands](VFD_ESC)
[Schematics](VFD_Schematics)

### Modifications

* [Coloring Display](VFD_Color)
* [Case Modding](VFD_Case)

---

# Receipt printers

### Technical details

* [EPSON TM-T88](P_E_T88)
* [EPSON TM-T200](P_E_T200)
* [EPSON TM-U210, TM-U220](P_E_U2x0)

at work...