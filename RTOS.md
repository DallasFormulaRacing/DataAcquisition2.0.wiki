# Mbed
- Based off of CMSIS-RTOS, which is not an RTOS itself — tt's a wrapper API layer for portability
- Mbed does not use FreeRTOS under the hood, it may be using Keil RTX
- **Mbed does not support multi-core usage**, and neither does vanilla FreeRTOS (there is a port of it for ARM that does)
- FreeRTOS is already available as a CMSIS pack

*We have no choice but to migrate to a different development environment, for when we upgrade to a dual-core DAQ...*