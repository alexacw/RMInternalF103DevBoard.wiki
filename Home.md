# RMInternalF103DevBoard
This is the repository showcasing the usage of ChibiOS on this cheap STM32F103C8T6 board equiped with a IMU, usb to serial converter and CAN bus transceiver. Implementation of common functions and peripherals used in the RoboMaster contest in the team ENTERPRIZE will be demoed here.

![alt text](https://github.com/alexacw/RMInternalF103DevBoard/blob/master/image.jpeg)

## Toolchain Setup (TBD)
### Windows 10
#### A. Using ChibiStudio
1. Head to https://sourceforge.net/projects/chibios/files/ChibiStudio/, download and unzip ChibiStudio_PreviewXXX.zip to your system drive's root (probably C:\\).
2. Run the provided Eclipse IDE through the "Chibi Studio GCC 7.0" shortcut.
3. Right click on toy Project Explorer -> Import.. -> choose "C/C++" then "Existing Code as Makefile Project"
4. In the "Existing Code Location" session, choose the folder of this repository. No need to choose for "Toolchain for Indexer Settings"
5. You can now compile the code by selecting the imported project ("RMInternalF103DevBoard") in your "Project Explorer", then click the hammer button on the top toolbar (or right click->Build Project) to build the project.
#### following steps are only for ST-link support
6. On the top menu bar, click "Run" -> "Debug Configurations", in the "GDB Hardware Debugging" session, create a new configuration
7. In the "Main" tab, under "C/C++ Application" input the compiled .elf file which is located inside the build folder in the cloned repository. (In my case "C:\Users\acw\Desktop\RMInternalF103DevBoard\build\RMInternalDev.elf")
8. In the "Debugger" tab, under GDB Setup, use "arm-none-eabi-gdb.exe" for "GDB Command", in the "Remote Target session", enable it, choose "Generic TCP/IP","localhost","3333"
9. In the "Startup" tab, in the white box under "Initialization Commands" session, input: 
```
monitor reset halt
monitor wait_halt
monitor poll
monitor flash probe 0
monitor stm32f1x mass_erase 0
monitor flash write_bank 0 C:/Users/User/Desktop/RMInternalF103DevBoard/build/RMInternalDev.bin 0
monitor reset halt
```
replace the path of the .bin file with the one you built of course.

10. Click apply and close everything.
11. To start Debugging with ST-Link, connect the all the devices, run "Run"->"External Tools"->"OpenOCD on STLink (prompts for .cfg target configuration)", in the file prompt choose "C:\ChibiStudio\tools\openocd\scripts\target\stm32f1x_stlink.cfg", you can also modify it so that it won't ask for a file again
12. After OpenOCD has started, you can use F11 to start flashing and debugging, the board have to be reset to start running again.


### Linux (Ubuntu)

1. Download and unzip ChibiOS 18.2.1 from https://sourceforge.net/projects/chibios/files/ChibiOS%20GPL3/Version%2018.2.1/

2. Move the ChibiOS folder to wherever you like, it also contains many demos showing the implementation of its RTOS features and supported HAL functions in different MCUs. 

3. Install the arm-gcc compiler by running `sudo apt install gcc-arm-none-eabi` OR download and install the newest version from ARM's website, install by copying the containing files of the zipped folder to /usr/, sudo is required.

4. Create a symbolic link in the repository folder to the unzipped ChibiOS by `ln -s [path to your donwloaded Chibios] ./ChibiOS_18.2.1`

5. Use `make -j4` in the root folder to compile, where "-j" specify the number of threads (4 here) used for compiling.

### Debugging with Ozone and jLink
1. Install SEGGER Ozone
2. Open the ozoneProj.jdebug project and connect the debugger via the SWD pins
3. Try it yourself
4. For new projects in Ozone, choose the correct MCU (STM32F103C8) and interface (SWD, USB, 1MHz), then open up the built .elf file (RMInternalDev.elf).


### Debugging with Openocd and STLink (TBD)

btw, VSCode is recommanded as the code editor and SEGGER Ozone with jLink as debugger.

## Demoed features (TBD)