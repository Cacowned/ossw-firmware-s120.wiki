### Introduction
To make it easier to build the firmware for OSSW, I am attempting to create a makefile, so there is no need anymore for the full version of Keil uVision. It is a work in progress, the current state is a makefile that has no errors and creates a bin/hex file, but uploading that to the OSSW results in a device that is constantly resetting.

The compiler/linker used in Keil uVision is ARMCC. I attempted to recreate the build environment as close as possible, but I have a few points where I'm really unsure whether what I did is correct:

TBD

### Requirements
The following tools are needed:

* GCC ARM Embedded (v 5-2015-q4-major used currently) https://launchpad.net/gcc-arm-embedded
* Nrf51 SDK 9.0 (same as used in Keil uVision) direct link: http://developer.nordicsemi.com/nRF5_SDK/nRF51_SDK_v9.x.x/nRF51_SDK_9.0.0_2e23562.zip
* GNU make