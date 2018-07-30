## Welcome
dfu-programmer is a Device Firmware Update based USB programmer for [Atmel](http://www.atmel.com/) chips with a USB bootloader.

This project was originally hosted in a Subversion repository at [sourceforge](http://sourceforge.net/projects/dfu-programmer/), but migrated here in 2014. We hope users will benefit from the enhanced support for open source collaboration that is offered by GitHub, and that we will benefit from more user input.

### Downloads
You can get the source directly from the GitHub repo, or you can download the stable release tarball from Sourceforge. Windows users can also download an executable version complete with USB drivers.
http://sourceforge.net/projects/dfu-programmer/files

### dfu-programmer documentation
Link to copy of the [documentation](http://htmlpreview.github.io/?http://github.com/dfu-programmer/dfu-programmer/blob/master/docs/dfu-programmer.html) in this repo

### Atmel bootloader usage documentation
[AVR32 UC3 A0, A1, A3, B0, B1 DFU Boot Loader v1.0.3](http://www.atmel.com/images/doc7745.pdf): Application note for batchISP & avr32 studio usage, fuse & user page information

[AVR32 UC3 C0, C1, C2 DFU Boot Loader v1.1.0](http://www.atmel.com/images/doc32166.pdf): Application note for batchISP & avr32 studio usage, fuse & user page information

[XMEGA DFU Protocol](http://www.atmel.com/Images/doc8429.pdf): Application Note for FLIP useage, IO pin configuration

[AT90USB Firmware Upgrade](http://www.atmel.com/Images/doc7769.pdf): Application Note for FLIP and AT90USB

### Atmel DFU Protocol Documentation
[UC3 USB DFU Bootloader Protocol](http://www.atmel.com/images/doc32131.pdf) - protocol for AVR32 devices

[AT89C5131 USB Bootloader Datasheet](http://www.atmel.com/Images/doc4287.pdf) - protocol for AT89C device

[AT90USB / ATmega#U4 USB DFU Bootloader Datasheet](http://www.atmel.com/Images/doc7618.pdf) - protocol for AT90USB and ATmega#U4

[AVR USB DFU Flip Protocol](http://www.atmel.com/images/doc8457.pdf) - protocol of FLIP

### Bootloader source code
[Source code for v1.0.3 AVR32 Bootloader from Atmel Software Framework](http://www.atmel.com/System/BaseForm.aspx?target=tcm:26-17580) see SERVICES/USB/CLASS/DFU/EXAMPLES/ISP/

### Bootloader binaries 
[ATMEGAxxUy and AT90USBxxx binaries](http://ww1.microchip.com/downloads/en/DeviceDoc/megaUSB_DFU_Bootloaders.zip)
For ATMEGAxxUy and AT90USBxxx  chips no source is available, just the hex files.

### Other Links
Mailing List: [dfu-programmer-user@lists.sourceforge.net](mailto:dfu-programmer-user@lists.sourceforge.net)

[DFU-Programmer Mailing List Admin](https://lists.sourceforge.net/lists/listinfo/dfu-programmer-user)

### SVN to git conversion
The original subversion repository at version 0.6.2 was converted to a git repository using svn2git https://github.com/nirvdrum/svn2git.