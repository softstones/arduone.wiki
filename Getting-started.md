You ordered a ArduOne from while1.eu, this wiki page will explain how to get started with this development board: the physical connections and the toolchain. After following this tutorial, you should be able to blink an LED with the ArduOne (the embedded equivalent of a 'Hello, World!' program).

# Physical Connections
## Power
The ArduOne is powered via 2.1mm barrel jack, the board should run on 5V DC. Every ArduOne is delivered with a USB to barrel jack cable, to make programming from a computer easy, so no need for a separate power supply.
## Serial
The development board is equipped with a RS232 port (DB9-male) for programming. Connect this to a computer either directly, or by using a USB to RS232 adapter cable. 

# Toolchain
The ArduOne can be programmed via the built in serial port, no separate programming devices are needed. In order to program the ArduOne on a Windows PC, you'll need the following applications:
* SDCC (Small Device C Compiler)
* TextPad
* FlashMagic 

We use TextPad as a code editor to create and edit our .c programs, SDCC turns our .c program into a .hex file. FlashMagic burns the .hex file onto the ArduOne.
## Installation
Installation of the applications is straightforward.
### SDCC
1. Download the newest executable (.exe) here:
* https://sourceforge.net/projects/sdcc/files/sdcc-win64/ (64 bit)
* https://sourceforge.net/projects/sdcc/files/sdcc-win32/ (32 bit)

The executable is stored in a directory called "4.0.0" for example, and is called something like "sdcc-4.0.0-x64-setup.exe" do not use the versions with "-rc" in the executable name.

2. Run the install wizard, standard options are fine. In the second last step, make sure the checkbox add to path is checked.
![](https://raw.githubusercontent.com/softstones/arduone/master/pictures/sdcc-checkbox.PNG)

3. Click Finish.
4. Open a terminal (hit windows key + R, and type: cmd.exe, hit enter) and type `sdcc -v`. If installation was successful, this command should display the installed modules and the SDCC version number, like this:
![](https://raw.githubusercontent.com/softstones/arduone/master/pictures/sdcc-check_version.PNG)

### TextPad
Download and install the appropriate version. Executables can be found here: https://www.textpad.com/download.

### FlashMagic
Download and install the classic version (v11.20) using the wizard, the newer versions don't support the 8051. The executable can be found here: https://www.flashmagictool.com/download.html&d=11.20/FlashMagic.exe.