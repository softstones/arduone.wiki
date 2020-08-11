This wiki page will explain how to get started with ArduOne P89C51RD2 development board. Most of the information here is based on the work done by Francisco Fontana (while1.eu).

We will discuss:
* The Physical Connections
* Setting up the tool chain on Windows 10
* Flashing your first program

After following this tutorial, you should be able to send a string of serial data from the ArduOne to a PC, and have a good starting point for your own projects with ArduOne.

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
* GnuWin32 (Make for Windows)

The work flow is as follows: we create a .c file in our text editor, then we'll compile the .c file with SDCC into a .ihx file (Intel HEX) and lastly with FM we'll flash the .ihx file to the ArduOne. This process is automated by using Make with a Makefile.

## Installation
Installation of the applications is straightforward.

### Text editor
There are many text editors available, the easiest is to use a text editor with a built in command window, but you're free to use any text editor. For this example I'll use Visual Studio Code (VSC). Download VSC here: https://code.visualstudio.com/ and run the install wizard, default options are fine.
### SDCC
Download the newest executable (.exe) here:
* https://sourceforge.net/projects/sdcc/files/sdcc-win64/ (64 bit)
* https://sourceforge.net/projects/sdcc/files/sdcc-win32/ (32 bit)

The executable is found in a directory called "4.0.0" for example, and is called something like "sdcc-4.0.0-x64-setup.exe" do not use the versions with "-rc" in the executable name. Run the install wizard, default options are fine. Make sure to take note of in which directory SDCC is installed.

### FlashMagic
Download and install the classic version (v11.20) using the wizard, the newer versions don't support the 8051. The executable can be found here: https://www.flashmagictool.com/download.html&d=11.20/FlashMagic.exe. Again default options are fine.

### GnuWin32
Download and install the "Complete package, except sources" from here: http://gnuwin32.sourceforge.net/packages/make.htm. Default options are fine. Take note of where GnuWin32 is installed.

### Adding paths to the System Variable PATH
In order to execute the applications we just installed from the command line, we need to add their paths to the System Variable PATH in Windows. Follow the steps below to do this:

1. Go to Control Panel > System > Advanced system settings > Environment Variables (under the 'Advanced' tab).
2. The bottom part of the window is called 'System variables', click on the 'Path' line on the bottom part of the window (you might need some scrolling), and 
3. Select edit on the bottom part of the window. This brings up the 'Edit environment variable' window.
4. Double click on an empty line and type the path to the `make.exe` directory (usually: `C:\Program Files (x86)\GnuWin32\bin`). After typing the entire path, hit enter. 
5. Repeat step 3 for SDCC (probably `C:\Program Files\SDCC\bin`) and Flash Magic (probably `C:\Program Files (x86)\Flash Magic`).
6. Click the 'Ok' button.
7. In the 'Environment Variables' window click the 'Ok' button.
8. In the 'System Properties' window, click the 'Ok' button.
9. Reboot the computer.
10. Open a Command Promt (Win+R > cmd.exe > hit enter), and check if the commands 'make', 'sdcc' and 'FM' work. If they don't, PATH was not set correctly.  

# Flashing our first program
Now that the tool chain is installed, I'll guide you through the actual programming process.
1. Clone or copy this repository to your harddrive.
2. Open Visual Studio Code.
3. In the menu bar go to 'File' > 'Open Folder' and select the 'hello_world' folder that you cloned from this repository.
4. In VSC, on the left hand side, double-click on `main.c` and `Makefile`, they are now opened in VSC.
5. In the menu bar go to 'Terminal' > 'New Terminal', this will open a PowerShell terminal on the bottom of VCS, with a working directory the same as the current project directory.
6. In the terminal execute the command `mode`, this will tell us which COM-ports are currently in use. To one of these COM-ports the ArduOne will be connected. Take note of this number (e.g. COM6).
7. Now we're going to edit the `Makefile` with VSC. Set `com` to the COM-port number we just found (e.g. 6). Hit ctrl+S to save the makefile.
8. On the ArduOne, make sure that all the DIP switches are down, and hit the reset button.
9. Go to the terminal window, and execute the following command: `make`. This command will compile the C-code, and flash the ArduOne.
10. Alternatively you can execute the `make` commands separately to see what's happening, to do this, execute the following commands consecutively: `make compile`, `make erase`, `make flash`and `make clean`. It's also possible to execute the SDCC and FM commands manually from any terminal, FM can even be used with a GUI.
11. On the ArduOne, flip all the DIP switches up again, and hit the reset button to start the newly flashed program.
12. Open up your favourite terminal program (I suggest Hterm or Putty), set it to 19200 baud, hit reset on the ArduOne and you should see "Hello, World" being printed.