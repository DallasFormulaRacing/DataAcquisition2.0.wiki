## Error when trying to flash the board (run/debug): No ST-LINK detected! Reconnect
- Not to be confused with build/clean
- Restart the ST-LINK server. For me, this was found in the following Windows directory: `C:\ST\STM32CubeCLT\STLinkServer\st-link-server.2.1.1-1.msi`

## Error in initializing st link device. Reason: st-link dll error
* Download stm32 Cube Programmer
* On the ST-LINK configuration area:
  * Click the refresh button for the Serial Number field
  * Mode: Under reset
  * Reset mode: Core reset
* Click Firmware Upgrade
* A pop-up window will appear to upgrade ST-Link on your dev board — go ahead and upgrade. This will be successful after the red & green debugging lights are done flashing

## LibUSB not detected by OpenOCD in in Mbed Studio
* Follow the instructions for in this [LibUSB Installation](https://technical.swissmicros.com/doc/libusb_install/libusb_install.html) article
* Ignore the step about initiating the board into bootloader mode
* In the _Select USB Device_ section, select _ST-Link Debug Interface_
* This will install the drivers for your debugger in such a way that Mbed can find it


## Debugging disabled by default in Mbed Studio

To enable line-by-line debugging, do the following:
* Navigate to `DAQ_System/mbed-os/tools/profiles/debug.json`
* Under `ARMC6.common`, you will see the line: `"-c", "--target=arm-arm-none-eabi", "-mthumb", "-g", "-O1"`
* Change `-O0` to `-O1`

TODO: This is a change we want to keep in our repo, but not in ARM's. Should we fork Mbed? Make a separate branch dedicated to storing our project-specific changes to the submodule? Should this file be an exception to the gitignore?