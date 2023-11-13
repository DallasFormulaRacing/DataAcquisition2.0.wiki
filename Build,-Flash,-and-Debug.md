## Table of Contents
- [Before You Start](#before-you-start)
- [Opening the Project](#opening-the-project)
- [Compiling/Building](#compiling-/-building)
  1. [Method 1: Using GUI Buttons](#method-1-using-gui-buttons)
  2. [Method 2: Using the Command Line](#method-2-using-the-command-line)
  3. [Method 3: Using a Pre-Configured VSCode "Task"](#method-3-using-a-pre-configured-vscode-task)
- [Flashing the Board](#flashing-the-board)
  1. [Method 1: Using CubeCLT](#method-1-using-cubeclt)
  2. [Method 2: Using a Pre-Configured VSCode "Task"](#method-2-using-a-pre-configured-vscode-task)
- [Debugging](#debugging)

## Before You Start
- To be safe that the `.ioc` file is not an issue, make sure you can build the program on CubeIDE.
- Install the following dependencies:
  - stm32CubeCLT (requires `Make` & stm32CubeIDE) — Flashing/erasing the program on the dev board's flash memory.
  - `CMake` (not to be confused with `Make`) — Compiling.
  - VSCode extensions
    - Embedded Tools by Microsoft — Viewing processor registers, RTOS data viewer, etc.
    - C/C++ by Microsoft — Syntax highlighting.
    - CMake Tools by Microsoft — a build generator. Note that the STM32 extension also installs Ninja. That is, CMake is leveraging Ninja to perform the compilation and linking, instead of Make.
    - GNU Linker Map Files
    - Arm Assembly

## Opening the Project
- Open VSCode after cloning this repo.
- Under the stm32 extension, import the project's `.cproject` file.
- The package manager, `vcpackage` will immediately start to configure CMake and Ninja for compiling the program.
- Select a build preset for CMake to use. `Release` is the most optimized for performance and reduced size of the resulting binaries. However, we cannot debug. So, for development, use the `Debug` preset. 


***
## Cleaning Previous Builds
- Deleting old build files (binaries, executables, debugging meta-data, etc.) may be necessary only occasionally.
- Do this first step if you want to ensure a "clean build."
- Under the CMake extension, click the ellipsis button to **clean** the project. This is removing any lingering binaries and executables from previous builds.

![image](https://github.com/crsz20/blink_411/assets/71054319/66d46963-44b8-4283-87a2-95b523ff7e8d)


***
## Compiling/Building

### Method 1: Using GUI Buttons
- Under the CMake extension, click the ellipsis button to clean the project. This is removing any lingering binaries and executables from previous builds.

![image](https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/71054319/ad3db700-5bf5-40af-8535-412b57b20bb8)

- Under the CMake extension, click on the **build** button.

![image](https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/71054319/7c0630bc-345a-452b-9f3e-bd1b09fa1cef)

- You should be able to see the output of building/compiling in the `./build/debug/build` directory.
- You will find the following important files: `.bin`, .`hex`, and `.elf` (Executable Linker File). Any one of these files can be used to flash the dev board.

### Method 2: Using the Command Line
- Open the terminal
- At the project's root directory, run the following command: `cmake --build ./build/debug/build --target DAQ_System`
- If you pay attention to the console output in the GUI method, this exact same command is used.

### Method 3: Using a Pre-Configured VSCode "Task"
- Assuming a Windows platform, press `ctrl+p`
- Type `task`
- Select `Build`
- This task is defined in the `.vs/tasks.json` file, and uses commands made available through stm32CubeCLT (Command Line Tool).


***
## Flashing the Board
### Method 1: Using CubeCLT
- Open the terminal
- At the project's root directory, run the following command: `STM32_Programmer_CLI -c port=SWD -w ./build/debug/build/blinkf411.elf 0x08000000`
- This command is enabling SWD for programming, and writing to the started address of the "code region" in flash memory (namely, `0x08000000`)

### Method 2: Using a Pre-Configured VSCode "Task"
- Assuming a Windows platform, press `ctrl+p`
- Type `task`
- Select `Flash`
- This task is defined in the `.vs/tasks.json` file, and uses commands made available through stm32CubeCLT (Command Line Tool).
- Since this uses the CLT's commands, **you may have to press the reset button **for the dev board to run your newly flashed code.


***
## Debugging
- Set a breakpoint
- Launch the debugger

![image](https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/71054319/7275f762-9913-4faa-ad51-371228a5b19a)

- Note that initializing the debugger also flashes the board.
- You can hit "Resume" to allow the board to run.
- Performing these debugging steps without a breakpoint is essentially the same as flashing the board and pressing the reset button.

![image](https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/71054319/ffca5db3-05fa-4af0-91e5-d0c41a09511a)

This gets you access to:
- Local variables
- Registers
- Values updated via Watch expressions.
- Peripheral view — see the contents of registers and peripherals.