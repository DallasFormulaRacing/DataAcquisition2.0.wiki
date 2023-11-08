## STM32 Development Environment
* **Primary language**: C++
* **Library**: Mbed OS 6
* ARM's Mbed library abstracts away ST's HAL library, which abstracts the hardware and bare-metal code. This allows us to program in such a way that is somewhat similar to Arduino — with ease
* It is worth noting that, if necessary, developers still have access to HAL and programming in C
* However, the Mbed library cannot be used in C files

Note: To familiarize with the [lines of STM32 microcontrollers](https://www.youtube.com/watch?v=rfBeq-Fu0hc)

### Installations
* Updating the microcontroller
  * Install and run the [ST-Link Driver](https://os.mbed.com/teams/st/wiki/ST-Link-Driver)
    * Follow the instructions in `readme.txt`
  * Install [Nucleo Firmware](https://os.mbed.com/teams/ST/wiki/Nucleo-Firmware)
    * Run `ST-LinkUpgrade.exe`
    * At this point, connect the STM32 board to your PC with the USB cable
    * Click Connect > confirm Yes to update the board's firmware
    * Your board is now ready to program!
* Setting up Mbed
  * [What Is Mbed OS (STM32)](https://www.youtube.com/watch?v=njYVIu0PyfQ&ab_channel=HamedAdefuwa)
  * Create an account at [Mbed's website](https://os.mbed.com/)
  * Install the [Mbed Studio IDE](https://os.mbed.com/studio/)
  * Now, let's test the board and dev environment with a traditional blink LED program!
    * Create a new program
    * **Example program**: `mbed-os-example-blinky`, under "MBED OS 6"
    * **Select target**: `NUCLEO-F446RE`
    * Make this the active program
    * Build the program by clicking the hammer (Mbed uses CMake, so the first build will take the longest)
    * Click the run button to upload the binaries to the board — done!

<br/>
<br/>

## Downloading the Codebase
* Typically, using `git clone https://github.com/...` would suffice
* However, our codebase is dependent on the Mbed OS library — a repo maintained by ARM.
* To add it to our codebase while having our dependencies updated at all times, we will be using Mbed as a [git submodule](https://www.youtube.com/watch?v=eJrh5IjWSGM&ab_channel=CameronMcKenzie)
* Instead, use `git clone --branch develop --recurse-submodules https:://github.com/...` to clone our DAQ repo and Mbed OS in one command, and to begin in our collaborative branch
* If done correctly, you should see the `DAQ_System/mbed-os/` folder and that you are in the `develop` branch