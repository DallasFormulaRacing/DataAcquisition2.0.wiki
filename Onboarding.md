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

### Remarks
* The Mbed Online Compiler is deprecated and replaced with ARM's Keil Studio
* Keil Studio is essentially the browser-based version of Mbed Studio — the layout and GUI are almost exactly the same. Personally, Mbed Studio is preferred due to faster error-catching, slightly more syntax highlighting, offline programming, access to terminal/serial monitor, and a more convenient way of running the code on the board. However, you are free to use whichever dev environment you like.
* Perhaps in the future we will explore the Mbed CLI to take advantage of the build system and move to a more robust dev environment, such as Visual Studio Code

<br/>
<br/>

## Version Control
### Git — Local Repo
* [Intro](https://www.youtube.com/watch?v=mJ-qvsxPHpY&ab_channel=NickWhite)
* [Local Workflow](https://www.youtube.com/watch?v=3a2x1iJFJWc&ab_channel=Udacity)
* [Branching Strategy](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
* Download & run the [installer](https://git-scm.com/downloads)
  * Accept all defaults
  * You will be given the following choices:
    * The default name of a repo's first branch
    * Which text editor to use
* Setup:<br />
`$ git config --global user.name "John Doe"`<br />
`$ git config --global user.email johndoe@example.com`
* There are many more commands, but generally all you need to know is this [cheat sheet](https://education.github.com/git-cheat-sheet-education.pdf)

### GitHub — Remote Repo
* Create an account — I suggest using your personal email
* Note: you can later use your school email as a secondary one for a Pro account
* Uploading code to Github demonstration: [Git vs. GitHub](https://www.youtube.com/watch?v=xJXgvr8bPes&ab_channel=Simplilearn)
* [Branch Workflow](https://www.youtube.com/watch?v=1SXpE08hvGs&ab_channel=Devchild)

### Remarks
The following are suggestions, not constraints:
* You do not necessarily have to use the command tool frequently
* Consider GUI apps (e.g. SourceTree, GitKraken, etc.). Having tried both, my personal suggestion is GitKraken.
* However, I highly recommend understanding the purpose of each commands & the typical order of using them
* Keep in mind, GUI apps do not provide all functionality — they are still useful visual

<br/>
<br/>

## Downloading the Codebase
* Typically, using `git clone https://github.com/...` would suffice
* However, our codebase is dependent on the Mbed OS library — a repo maintained by ARM.
* To add it to our codebase while having our dependencies updated at all times, we will be using Mbed as a [git submodule](https://www.youtube.com/watch?v=eJrh5IjWSGM&ab_channel=CameronMcKenzie)
* Instead, use `git clone --branch develop --recurse-submodules https:://github.com/...` to clone our DAQ repo and Mbed OS in one command, and to begin in our collaborative branch
* If done correctly, you should see the `DAQ_System/mbed-os/` folder and that you are in the `develop` branch