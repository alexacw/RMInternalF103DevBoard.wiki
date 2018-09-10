
### Linux (Ubuntu)

1. Download and unzip ChibiOS 18.2.1 from https://sourceforge.net/projects/chibios/files/ChibiOS%20GPL3/Version%2018.2.1/

2. Move the ChibiOS folder to wherever you like, it also contains many demos showing the implementation of its RTOS features and supported HAL functions in different MCUs. 

3. Install the arm-gcc compiler by running `sudo apt install gcc-arm-none-eabi` OR download and install the newest version from ARM's website, install by copying the containing files of the zipped folder to /usr/, sudo is required.

4. Create a symbolic link in the repository folder to the unzipped ChibiOS by `ln -s [path to your donwloaded Chibios] ./ChibiOS_18.2.1`

5. Use `make -j4` in the root folder to compile, where "-j" specify the number of threads (4 here) used for compiling.
