
~~~~~~~~~~~~~STM32 NUCLEO-F429ZI (144 pin)~~~~~~~~~~~~~~~~~~~~~~~~~~
=====CAN Bus=====
CAN1_RX = PD0
CAN1_TX = PD1

=====SD Card (SPI_1)=====
MOSI = PB5
MISO = PB4
SCK  = PB3
CS   = PA40 or PA15

====Motion Sensor (I2C_1)====
SCL = PB8
SDA = PB9

===4 Linear Potentiometers===
analog_linpot1 = PA3
analog_linpot2 = PC0
analog_linpot3 = PF3
analog_linpot4 = PF5

===Comms with Teensy (SPI_2)===
MOSI = PC3
MISO = PC2
SCK  = PB10
CS   = PB12

~~~~~~~~~~~~~~~~teensy 4.1~~~~~~~~~~~~~~~~~~~~
====Comms with STM (original SPI)====
MOSI = 11
MISO = 12
SCK  = 13
CS   = 10

=====GPS (original I2C)=====
SCL = 19
SDA = 18

=====Digital Air Pressure (I2C_1)=====
SCL = 17
SDA = 16

=====Strain Gauges (Pairs of Digital Pins)=====
1 & 2
3 & 4
5 & 6


~~~~~~~~~~~~pcb Connectors~~~~~~~~~~~~~
Strain gauges & Linpots may need dedicated connectors (these will get power/ground from stm)
For ECU (must receive power & ground from here)