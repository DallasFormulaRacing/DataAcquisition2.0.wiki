* Insert the micro SD card **prior** to your intended recording session
* Connect the microcontroller to your computer via USB
* Open Tera Term
* Select `Serial`. The target should match the hardware being used (e.g., `Arduino Uno` when using the air pressure sensor)

![Tera Term Boot Up Screen](https://github.com/DallasFormulaRacing/DataAcquisition2.0/blob/develop/Images/TeraTerm_BootUp.png)

* Select `OK`
* You will immediately see sensor readings output to the screen

![Tera Term Sample Output](https://github.com/DallasFormulaRacing/DataAcquisition2.0/blob/develop/Images/TeraTerm_SampleOutput.png)

## Current Workaround for the Air Pressure Sensor
* To start a new data logging session, make sure to do _all _of the following:
  * Insert the micro SD card
  * Connect the USB cable to your computer
  * Press the reset button on the microcontroller (Located in the corner, next to the USB port)
* To end the data logging session, you can do _either _of the following:
  * Eject the micro SD card
  * Eject the USB cable