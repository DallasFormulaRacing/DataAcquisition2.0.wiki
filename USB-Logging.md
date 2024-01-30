## Enabling FreeRTOS

The USB host library's auto-generated code is implemented differently from when the project is configured as simply bare-metal.

At a first glance, it seemed that the VBUS power supply had to be activated manually. However, it fails to activate because the USB Host library seems to be unable to initialize its Host Controller Driver (HCD) properly. Debugging and stepping through resulted in getting caught in an infinite loop of `HAL_Delay()`s.

The library also [automatically creates a thread behind-the-scenes](https://community.st.com/t5/stm32-mcus-embedded-software/usb-host-fat32-does-not-work-with-freertos/td-p/237673). This is where `USBH_Process()` becomes utilized. It may be worth trying to change the priority level and increase the stack size within the USB Host configurations.

This [PR](https://github.com/STMicroelectronics/STM32CubeF7/issues/47) may have some leads as to how USB Host is expected to be used within an RTOS environment — provided that the stack memory is large enough. [A size of 1024 may be suitable](https://community.st.com/t5/stm32-mcus-embedded-software/problems-with-usb-host-msc-fatfs-with-freertos-on-a-nucleo-h745/td-p/63937). As well as a [higher priority level](https://community.st.com/t5/stm32-mcus-embedded-software/usb-host-library-in-rtos-mode/td-p/320358).

The example referenced in that PR also seems to be consistent with the recommended usage as suggested by the Application Note on [page 37](https://www.st.com/resource/en/user_manual/um1720-stm32cube-usb-host-library-stmicroelectronics.pdf).

Newlib is possibly relevant? [Reference](https://community.st.com/t5/stm32cubeide-mcus/setup-freertos-and-usb-host-with-stm32cubeide/td-p/277727).