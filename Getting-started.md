You ordered a ArduOne from while1.eu, this wiki page will explain how to get started with this development board: the physical connections and the toolchain. After following this tutorial, you should be able to blink an LED with the ArduOne (the embedded equivalent of a 'Hello, World!' program). Most of the information here is based on the work done by Francisco Fontana (while1.eu).

# Physical Connections
## Power
The ArduOne is powered via 2.1mm barrel jack, the board should run on 5V DC. Every ArduOne is delivered with a USB to barrel jack cable, to make programming from a computer easy, so no need for a separate power supply.
## Serial
The development board is equipped with a RS232 port (DB9-male) for programming. Connect this to a computer either directly using a straight serial cable, or by using a USB to RS232 adapter cable. 

# Toolchain
The ArduOne can be programmed via the built in serial port, no separate programming devices are needed. In order to program the ArduOne on a Windows PC, you'll need the following applications:
* Text editor
* Small Device C Compiler (SDCC)
* FlashMagic (FM)
* GNUwin32 (Make for Windows)

The work flow is as follows: we create a .c file in our text editor, then we'll compile the .c file with SDCC into a .ihx file (Intel HEX) and lastly with FM we'll flash the .ihx file to the ArduOne.

## Installation
Installation of the applications is straightforward.

### Text editor
There are many text editors available, the easiest is to use a text editor with a built in command window, but you're free to use any text editor. For this example I'll use Visual Studio Code (download here: https://code.visualstudio.com/) and run the install wizard, default options are fine.
### SDCC
Download the newest executable (.exe) here:
* https://sourceforge.net/projects/sdcc/files/sdcc-win64/ (64 bit)
* https://sourceforge.net/projects/sdcc/files/sdcc-win32/ (32 bit)

The executable is found in a directory called "4.0.0" for example, and is called something like "sdcc-4.0.0-x64-setup.exe" do not use the versions with "-rc" in the executable name. Run the install wizard, default options are fine. Make sure to take note of in which directory SDCC is installed.

### FlashMagic
Download and install the classic version (v11.20) using the wizard, the newer versions don't support the 8051. The executable can be found here: https://www.flashmagictool.com/download.html&d=11.20/FlashMagic.exe. Again default options are fine.

### GNUwin32
Download and install the "Complete package, except sources" from here: http://gnuwin32.sourceforge.net/packages/make.htm. Default options are fine.