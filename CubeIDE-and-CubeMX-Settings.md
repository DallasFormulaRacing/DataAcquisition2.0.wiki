## Table of Contents
- [CubeIDE](#cubeide)
  1. [`printf` Retargeting](#printf-retargeting)
  2. [Enabling Floating Point Values for `printf`](#enabling-floating-point-values-for-printf)
  3. [Separating C & C++](#separating-c--c)
- [CubeMX](#cubemx)
  * [Code Generator](#code-generator)
  * [Analog](#analog)
    1. [ADC1](#adc1)
  * [System Core](#system-core)
    1. [Sys](#sys)
  * [Middleware](#middleware)
    1. [FreeRTOS](#freertos)


# CubeIDE
Configurations we made to the compiler or project through CubeIDE.

### `printf()` Retargeting
- Via UART/USART: Shawn Hymdel's article, [How to Use printf on stm32](https://shawnhymel.com/1873/how-to-use-printf-on-stm32/).
- Remove `syscall.c` from build.
- Uses `UART_HAL_Transmit()` when overriding the C library functions.
- Make sure to add the `RetargetInit()` function.

Note that `printf()` is not ideal for use in an RTOS environment. A lot of C features are not thread-safe.

### Enabling Floating Point Values for `printf()`
Right-click project > Properties > C/C++ Build > Settings > MCU Settings > Enable `Use float with printf from newlib-nano (-u _printf_float)`

![image](https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/71054319/26ff3a0e-6f11-47f2-8a61-16777b25b43e)

This caused the following errors/warnings:

![image](https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/71054319/1b2b2c31-bff8-42bc-ad8b-b1faa967657c)

![image](https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/71054319/1886b0d0-2161-4ab3-932c-7287dda35c55)

To fix this, the following functions were added to the `retarget` files with empty implementations:
- `_getpid()`
- `_kill()`
- `_exit()`

Although this enables floating point values for printing, the floats are printed on the serial console only if the firmware is compiled/flashed with CubeIDE.

### Separating C & C++
- Reference article: [Where to add new h and cpp file in stm32cubeide project](https://stackoverflow.com/questions/68306194/where-to-add-new-h-and-cpp-file-in-stm32cubeide-project)
- Creating a separate `Program/` folder with `app.hpp` and `app.cpp` that contains a new super loop function to escape from the auto-generated `main.c` super loop.
- Right-click Project > Properties > C/C++ Build > Tool Setting (tab) > MCU GCC Compiler or MCU G++ Compiler > Include paths
- For C++ files, change the Include Paths config for the G++ compiler instead of the GCC compiler

![image](https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/71054319/b12098be-e712-4668-9426-4db51b4a9905)

Then, you may get an "undefined reference" error for the calling code. In this case, `cppMain()` had an undefined reference, despite the `#include ""` lines and changing the Include Paths settings of the compiler.
- Reference article: [Undefined reference to function stm32cubeide](https://pcbartists.com/firmware/stm32-firmware/undefined-reference-to-function-stm32-cubeide-solution/)
- Right-click Project > Properties > C/C++ General > Paths and Symbols > "Source Location" tab > Add Folder

![image](https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/71054319/d420a04f-7e09-4b39-9b27-1afcd911952e)

Finally, you may need to add `extern` guards. In this case because C++ code was calling for `retarget.h`, a C file, the following changes was made:
```C
// All credit to Carmine Noviello for this code
// https://github.com/cnoviello/mastering-stm32/blob/master/nucleo-f030R8/system/include/retarget/retarget.h

#ifndef _RETARGET_H__
#define _RETARGET_H__

#ifdef __cplusplus
extern "C" {
#endif

// The rest of the code
...

#ifdef __cplusplus
}
#endif

#endif //#ifndef _RETARGET_H__
```


***
# CubeMx
Configurations we made to `.ioc` configs for code generation through CubeMX.

## Code Generator
- To split the auto-generated code on a per-peripheral basis, open the `.ioc` file > Project Manager > Code Generator > Enable `Generate peripheral initialization as a pair of '.c/.h' files per peripheral`

![image](https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/71054319/e2d5cda2-56c5-4d17-b111-c7919781a13a)



## Analog
### ADC1
- Enable `IN0` (channel 0)
- Continuous Conversion: `Enabled`

## System Core
### Sys
- Timebase Source: `TIM6`
  - FreeRTOS uses SysTick, which is the default timer for this setting. So this was changed as TIM6 and TIM7 are more power-friendly.

## Middleware
### FreeRTOS
- Default task is left alone (CubeMX does not allow removing this task).
