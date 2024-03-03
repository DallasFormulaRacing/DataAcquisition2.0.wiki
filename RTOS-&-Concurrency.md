Data logging will be the most time consuming task. Setting this to a low priority to prevent preemption over sampling threads would ideal because 1) to avoid hanging too long mid-sampling, and 2) to transmit to the storage device while (almost) simultaneously reading. However, the [FatFS library has critical sections](https://irtos.sourceforge.net/FAT32_ChaN/doc/en/appnote.html#critical) that must not be interrupted. So, increasing the priority of data logging is reasonable to ensure no other task is preempting and interrupting.

Some concerns with this approach:
- Temporarily disabling interrupts may be necessary, but we need a consistent timer for setting a timestamp and queuing the payload.
- Can DMA for SPI/SDIO/SDMMC/USB be used to alleviate this constraint?

This approach seems to work on other projects. Setting FatFS to a lower priority seems to lead to hard fault errors or unreliable data logging. Making it the highest priority fixed the issues, according to forums. There is an example project using FreeRTOS, FatFS (across two different tasks), and an LED blinky [here](https://github.com/Bsm-B/Stm32-FatFs-FreeRTOS/tree/main).

Or, I may be misunderstanding an interruption due to an "accidental failure" with a typical interrupt signal. From the FatFS API docs:
> accidental failure, such as sudden blackout, incorrect disk removal and unrecoverable disk error

If using a hardware timer is an issue for creating more accurate timestamps, the data logging task can create the timestamp at the beginning of its routine by calculating using the frequency and tick count.

Keeping the logging task in highest priority may still be of interest to prevent the queue from being overflowed and losing timestamps. Giving it a lower priority may risk "starving" it due to the sheer amount of sampling threads that will be preempting.

## Thread Priority Assignment
- Data Logging
  - Highest priority.
  - Will periodically preempt over the sampling threads.
- Data Sampling
  - Each sensor to be sampled will be assigned its own thread for reading.
  - All sensors will share the same priority level.

## Interrupt signals
Interrupt signals preempt over all tasks by default.
- User button — to enable/disable data logging.
- Hardware timer — to periodically indicate when to create a timestamp and post the current data payload to the queue.

## Data Handling
- Sampling threads will update an in-progress copy of a data payload struct.
- Hardware timer will provide the timestamp and initiate inserting the payload into the queue.
- The queue will be shared between the sampling and logging threads — a mutex is required.
- The logging thread grab the next payload from the queue and maintain a local copy. So, requesting to lock the mutex to the queue will only be necessary when inserting to or grabbing from the queue.
- Idea: enable a semaphore at the hardware timer interrupt. A task dedicated to creating a timestamp and inserting to the queue may use this semaphore, and have a priority over the sampling tasks but lesser than that of the logging task. This may be better than interrupting mid-log and creating a timestamp immediately or waiting until the next log to associate data payload with a timestamp.

## Rate-Monotonic Scheduling (RMS)

## Payload

The data struct may be able to make do with atomic variables, without a mutex. In fact, we can make the struct itself atomic.

- https://stackoverflow.com/questions/2797891/is-is-necessary-to-create-a-mutex-for-a-read-only-thread-and-a-write-only-thread
- https://stackoverflow.com/questions/68916493/qt-do-i-need-a-mutex-if-there-is-only-one-writer-thread
- https://stackoverflow.com/questions/31978324/what-exactly-is-stdatomic



# Mbed
- Based off of CMSIS-RTOS, which is not an RTOS itself — tt's a wrapper API layer for portability
- Mbed does not use FreeRTOS under the hood, it may be using Keil RTX
- **Mbed does not support multi-core usage**, and neither does vanilla FreeRTOS (there is a port of it for ARM that does)
- FreeRTOS is already available as a CMSIS pack

*We have no choice but to migrate to a different development environment, for when we upgrade to a dual-core DAQ...*