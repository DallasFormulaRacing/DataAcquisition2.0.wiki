## CAN FD
* STMicroelectronics
  * [External Loopback Mode](https://www.youtube.com/watch?v=4xVnlDdouBg)
  * [FDCAN Normal Operating Mode](https://www.youtube.com/watch?v=xGRvVKfs2-0)
  * Application Note - [Intro to FDCAN peripherals for stm32 product classes](https://www.st.com/resource/en/application_note/an5348-introduction-to-fdcan-peripherals-for-stm32-product-classes-stmicroelectronics.pdf)
* ControllersTech
  * [Loopback Mode](https://www.youtube.com/watch?v=kXyzaaSk6Qs)
  * [Loopback Mode, filter config](https://www.youtube.com/watch?v=JfWlIY0zAIc)

## CAN 2.0
* [ControllersTech: CAN Normal Mode](https://www.youtube.com/watch?v=KHNRftBa1Vc)

## CAN FD vs 2.0
* [Benefits & Challenges of Both](https://www.linkedin.com/advice/3/what-benefits-challenges-using-can-fd-over#:~:text=CAN%20FD%20is%20an%20extension,the%20arbitration%20and%20acknowledgment%20phases.)
* [Transitioning from 2.0 to FD](https://www.can-cia.org/fileadmin/resources/documents/proceedings/2015_esparza.pdf)
* [Can 2.0 Vs. Can Fd](https://medium.com/@dorlecontrols/can-2-0-vs-can-fd-the-evolution-of-controller-area-network-4994c9ef0116)
* [CAN FD Wikipedia page](https://en.wikipedia.org/wiki/CAN_FD)

## Timing Calculators
* [Bit Timing Calculator for CAN FD](https://www.kvaser.com/support/calculators/can-fd-bit-timing-calculator/)
* [Timing Calculations](http://www.bittiming.can-wiki.info/)
* [Baud Rate Calculator](https://www.seeedstudio.com/blog/2020/06/05/mcp2515-can-bus-arduino-tutorial-getting-started-interfacing-applications/)

## ECU
* [ECU Product Page & Docs](https://pe-ltd.com/product/pe3-8400p/)
* [PE3 CAN addresses and format](https://pe-ltd.com/assets/AN400_CAN_Protocol_C.pdf)


## Examples
* Basic [Mbed & CubeIDE Example](https://matthewtran.dev/2020/01/setting-up-the-can-bus-on-stm32/)
* Example of [Frame Field Population & Loopback Mode Testing](https://controllerstech.com/can-protocol-in-stm32/)
* [Mbed Article](https://os.mbed.com/users/WiredHome/notebook/can---getting-started/)
* [Mbed Forum](https://os.mbed.com/questions/82558/CAN-example-on-LP1768/)
* [Two STMs](https://os.mbed.com/users/hudakz/code/CAN_Hello/)

## Misc.
* [Arduino spi-to-can transmitter shield](https://learn.sparkfun.com/tutorials/can-bus-shield-hookup-guide/all)
  * OBD-II pins:
    * Hi - 3
    * Lo - 5
    * Ground - 2
* [Mbed's CAN API](https://os.mbed.com/docs/mbed-os/v6.16/apis/other-driver-apis.html)
* [Building the Circuit with the MCP2551 IC](http://www.learningaboutelectronics.com/Articles/MCP2551-CAN-transceiver-circuit.php)
* [SOIC to DIP soldering package](https://learn.sparkfun.com/tutorials/8-pin-soic-to-dip-adapter-hookup-guide/all)

## Potential Libraries
* [Modified NoMutex](https://github.com/pilotak/NoMutexCAN)
  * [Issues with Mutex implementation](https://os.mbed.com/questions/78159/CAN-Example-dosent-work-with-MBED-OS/)
  * [Printing](https://os.mbed.com/questions/87386/Facing-issue-in-canreadCANMessage-msg/)
