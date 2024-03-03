## Salae Logic Analyzer Guides
- [CAN Analyzer: User-Guide](https://support.saleae.com/protocol-analyzers/analyzer-user-guides/using-can)
- [Learn CAN](https://support.saleae.com/tutorials/learning-portal/learning-resources/learn-can)
  - Has a decent list for each bit on the bus

## SAE J1939 Standard References
- [Touch encoder product](https://grayhill.github.io/comm_protocols/sae_j1939.html)
- GitHub: [Open-SAE-J1939](https://github.com/DanielMartensson/Open-SAE-J1939)
  - Note the 3 other repos linked in the README
- [KSaver's Intro](https://www.kvaser.com/about-can/higher-layer-protocols/j1939-introduction/)
  - Note that you can click to the next page for more info
- [Vector's Intro](https://cdn.vector.com/cms/content/know-how/_application-notes/AN-ION-1-3100_Introduction_to_J1939.pdf)
- [Bukhard's Intro](https://embeddeduse.com/2020/01/17/introduction-to-the-sae-j1939-standard/)
- [Understanding J1939](https://www.influxbigdata.in/j1939)
- [Colorato State University presentation](https://www.engr.colostate.edu/~jdaily/CyberBoat/Introduction%20to%20SAE%20J1939%20-%20CyberBoat%202022.pdf)

A bunch of tabs from the other day...
- [standard vs extended](https://medium.com/@mohammednumeir13/can-protocol-standard-vs-extended-can-5f0c89b47426)
- [types of CAN frames](https://medium.com/@mohammednumeir13/can-protocol-types-of-can-frames-51c8444176bb)
- [error detection & fault confinement](https://medium.com/@mohammednumeir13/can-protocol-can-error-detection-and-fault-confinement-c13c2cdea2ed)
- [CAN in stm32](https://medium.com/@mohammednumeir13/can-protocol-can-error-detection-and-fault-confinement-c13c2cdea2ed)
- [CAN in stm32 part 2](https://medium.com/@harshdixit1981/can-protocol-in-stm32-part-ii-59c9fb75b6e2)
- [CAN VS CAN FD](https://www.influxbigdata.in/post/can-vs-can-fd-know-the-difference-simple-explanation#:~:text=The%20significant%20difference%20lies%20in,0%2D64%20bytes%20per%20frame.)
- [CAN paper](https://www.eecs.umich.edu/courses/eecs461/doc/CAN_notes.pdf)
- [CSS: intro to j1939](https://www.csselectronics.com/pages/j1939-explained-simple-intro-tutorial)
- [The relationship between SAE-J1939 and CAN2.0](https://www.cdebyte.com/news/414)
- [CSS: CAN ID to PGN converter](https://www.csselectronics.com/pages/j1939-pgn-conversion-tool)
- [CSS: CAN ID to PGN converter spreadsheet](https://docs.google.com/spreadsheets/d/10f7-TFU9oViSQZYGFYVPDia2w1hd5eOPMlgJXmx31Lg/edit#gid=1130918092)
- [app laher](https://www.autonerdz.com/yabbfiles/Attachments/j1939-71.pdf)
- 

## CAN FD
* STMicroelectronics
  * [External Loopback Mode](https://www.youtube.com/watch?v=4xVnlDdouBg)
  * [FDCAN Normal Operating Mode](https://www.youtube.com/watch?v=xGRvVKfs2-0)
  * Application Note - [Intro to FDCAN peripherals for stm32 product classes](https://www.st.com/resource/en/application_note/an5348-introduction-to-fdcan-peripherals-for-stm32-product-classes-stmicroelectronics.pdf)
  * High-level Basix Extended [bxCAN peripheral](https://www.st.com/resource/en/product_training/STM32F7_Peripheral_bxCAN.pdf)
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

Conclusion: CAN FD is backwards compatible wit CAN 2.0 (aka "Classic" or "Classical" CAN), but not interchangeable.

How do we configure FD to work with 2.0?
- [STM32H7 CAN FD configured as classic CAN 2.0](https://community.st.com/t5/stm32cubemx-mcus/stm32h7-can-fd-configured-as-classic-can-2-0/td-p/302981)
- [CAN Bus 2.0 and CAN bus FD](https://community.st.com/t5/stm32-mcus-products/can-bus-2-0-and-can-bus-fd/td-p/156233)
- [Is there hardware compatibility between CAN 2.0 High Speed, Low Speed and CAN-FD?](https://electronics.stackexchange.com/questions/485518/is-there-hardware-compatibility-between-can-2-0-high-speed-low-speed-and-can-fd)
- [CAN and CAN-FD — a brief tutorial](https://www.computer-solutions.co.uk/info/Embedded_tutorials/can_tutorial.htm)
- [Compatibility of CAN and CAN FD](https://noelscher.com/blog/posts/compatibility-of-can-and-can-fd/)
- [CAN FD — the basic idea](https://www.can-cia.org/can-knowledge/can/can-fd/)
- [Adventures with CAN FD using open-source firmware](https://www.quantulum.co.uk/blog/adventures-in-can-fd/)
- [Can FDCAN work with CAN 2.0B devices?](https://community.st.com/t5/stm32-mcus-products/can-fdcan-work-with-can-2-0b-devices/td-p/85734)
- [Correct settings for FDCAN in CAN2.0 Mode using a ST G431KB Microcontroller](https://community.st.com/t5/stm32-mcus-products/correct-settings-for-fdcan-in-can2-0-mode-using-a-st-g431kb/td-p/225659)
- [CAN Guides](https://www.csselectronics.com/pages/can-bus-intros-tutorials)
- [Basics of CAN protocol](https://www.keyence.com/ss/products/daq/lab/candata/protocol.jsp)

## Timing Calculators
* [Bit Timing Calculator for CAN FD](https://www.kvaser.com/support/calculators/can-fd-bit-timing-calculator/)
* [Timing Calculations](http://www.bittiming.can-wiki.info/)
* [Baud Rate Calculator](https://www.seeedstudio.com/blog/2020/06/05/mcp2515-can-bus-arduino-tutorial-getting-started-interfacing-applications/)
* [Timing requirements explained](https://www.nxp.com/docs/en/application-note/AN1798.pdf)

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


Input to be expected from ECU sensors:
  - [ ] RPM
  - [ ] TPS
  - [ ] Fuel Open Time
  - [ ] Ignition Angle
  - [ ] Barometer
  - [ ] MAP
  - [ ] Lambda 
