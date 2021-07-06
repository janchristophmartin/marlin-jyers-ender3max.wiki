# Environment: 

Use [VSCODE](https://code.visualstudio.com/) and [PlatformIO](https://platformio.org/) on Windows

# Jyers Firmware Sources

* The configurations can be compiled with [Jyers Firmware release v1.3.4](https://github.com/Jyers/Marlin/releases/tag/v1.3.4) based on [Marlin 2.0.8](https://github.com/MarlinFirmware/Marlin/releases/tag/2.0.8.2)
* Download the sources as a [ZIP Archive](https://github.com/Jyers/Marlin/archive/refs/tags/v1.3.4.zip) and unzip.

# Configurations

* Download the configurations for the Ender-3 Max from [here](https://github.com/janchristophmartin/marlin-jyers-ender3max/tree/main/Ender-3%20Max%20V2)
* Copy both 'Configuration.h' and 'Configuration_adv.h' into the 'Marlin\' folder also containing 'Marlin.ino'

# Compile

* Compile using the 'Auto Build Marlin' Plugin
* You will find the resulting '.bin' firmware in the '.pio\build\STM32F103RET6_creality' folder

# Installation

* Copy the '.bin' firmware onto a clean, FAT32 formatted micro SD card
* Insert card into the printer and wait ~10 sec until the main menu appears

Please note: The bootloader will only install the firmware if its file name differs from the file name of the previously installed firmware

Next step: [Setup and Calibration](https://github.com/janchristophmartin/marlin-jyers-ender3max/wiki/Setup-and-Calibration)