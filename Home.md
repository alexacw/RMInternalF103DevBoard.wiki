# RMInternalF103DevBoard
This is the repository showcasing the usage of ChibiOS on this cheap STM32F103C8T6 board equiped with a IMU, usb to serial converter and CAN bus transceiver. Implementation of common functions and peripherals used in the RoboMaster contest by our team ENTERPRIZE will be demonstrated here.

![](https://github.com/alexacw/RMInternalF103DevBoard/blob/master/image.jpeg)

## Why ChibiOS?
ChibiOS is a embedded RTOS which also comes with its own HAL (Hardware Abstraction Layer), and some useful utilities like the chprintf() and the command shell.

With these functions one can easily program a high performance embedded system.

However, basic RTOS concepts and electrical knowledge are prerequisites, while C/C++ programming basis is fundamental to embedded system development.

For documentation of ChibiOS, we will most often refer to the ChibiOS/RT 5.0.0 Reference Manual and ChibiOS/HAL 6.0.1 Reference Manual available [here](http://chibios.org/dokuwiki/doku.php?id=chibios:documentation:start)

For the STM32 chip itself, please refer to the reference manual and the datasheet, where the reference manual shows to low level details of the peripherals, and the datasheet shows the mapping of function (more importantly the alternate function mapping on pins)

[STM32F1 Reference manual](https://www.st.com/content/ccc/resource/technical/document/reference_manual/59/b9/ba/7f/11/af/43/d5/CD00171190.pdf/files/CD00171190.pdf/jcr:content/translations/en.CD00171190.pdf)

[STM32F103x8/B Datasheet](https://www.st.com/resource/en/datasheet/cd00161566.pdf)