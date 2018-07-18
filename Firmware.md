# Dexter Firmware 

[Dexter Firmware](https://github.com/HaddingtonDynamics/Dexter/tree/master/Firmware) - Deprecate this non-wiki file?? 

NEW: See [Updating Dexter Firmware](Firmware-Updating) (bringing THAT file into the WiKi - Brant)

Dexter runs "Ubuntu 12.04 LTS" from the [Micro SD card](SD-Card-Image) on it's [MicroZed](http://zedboard.org/product/microzed) board and automatically starts a program called [DexRun.c](https://github.com/HaddingtonDynamics/Dexter/blob/master/Firmware/DexRun.c) (used to be iotest.c) on startup.

DexRun.c is the interface between the ethernet port and the [FPGA](Gateware) and controls Dexter's hardware (motors, encoders, etc...). It opens a socket and accepts commands from [DDE](DDE) and sends data back. See [DexRun-DDE-communications](DexRun-DDE-communications) for more detail.

DexRun.c also provides a few local functions. For example, onboard motion planning is being developed. 

To update the onboard firmware, follow the directions [here](https://github.com/HaddingtonDynamics/Dexter/blob/master/Firmware/README).

Although the version of the MicroZed board doesn't have a screen, you can [SSH into Dexter](SSH-into-Dexter) from any network connected PC. 

It is possible to install and run other programs on Dexter. For example, you can install Node.js and [run a web server / socket interface](nodejs-webserver) in order to access the robot without any installed software on your PC.