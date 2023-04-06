## 2023 — Brute Forced Prototype
### High-Level System Diagram
<img src="https://github.com/DallasFormulaRacing/DataAcquisition2.0/blob/develop/Images/HighLevelDiagram_BruteForcedDAQ.svg?raw=true" width="1000">

### STM32 NUCLEO-F429ZI Pinmap
* CAN Bus via `CAN1` Peripheral
  * CAN1_RX = PD0
  * CAN1_TX = PD1

* SD Card via `SPI_1` Peripheral
  * MOSI = PB5
  * MISO = PB4
  * SCK  = PB3
  * CS   = PA4

* Motion Sensor via `I2C_1` Peripheral
  * SCL = PB8
  * SDA = PB9

* 4 Linear Potentiometers via analog pins
  * analog_linpot1 = PA3
  * analog_linpot2 = PC0
  * analog_linpot3 = PF3
  * analog_linpot4 = PF5

* Communication with Teensy via `SPI_2` peripheral
  * MOSI = PC3
  * MISO = PC2
  * SCK  = PB10
  * CS   = PB12


### Teensy 4.1 Pinmap
* Communication with STM original SPI Peripheral
  * MOSI = 11
  * MISO = 12
  * SCK  = 13
  * CS   = 10

* GPS via original I2C Peripheral
  * SCL = 19
  * SDA = 18

* Digital Air Pressure via `I2C_1` Peripheral
  * SCL = 17
  * SDA = 16

* Strain Gauges via Pairs of Digital Pins
  * 1 & 2
  * 3 & 4
  * 5 & 6


### PCB Connectors
* Linpots may need dedicated connectors (these will get power/ground from stm)
* For ECU (must receive power & ground for the other sensors)