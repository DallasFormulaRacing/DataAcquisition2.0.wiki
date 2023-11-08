## Serial Viewer on VSCode.
- Download the Serial Viewer extension.
- Open the **Serial Monitor** tab in the terminal.
- Configure the settings as necessary.

For example:
- Suppose a USART peripheral is outputting serial data through a virtual COM port using the following configurations:

![image](https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/71054319/62caf56c-cdfa-46c6-908b-c293181af777)

- So, we replicate these settings on the Serial Viewer
  - Note, that for the 8-bit word length configured on USART, we set 7 data bits on the Serial Viewer. This is because the 8th bit is the stop bit.

![image](https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/71054319/7ee217f5-3375-4c3c-afb3-f351fa355adf)

* It is worth noting that this VSCode extension allows you to log serial output as a text file.

## Tera Term
**This is recommended for DAQ users, not maintainers and developers. Below is an example for viewing serial output from an Arduino Uno R3.**

* Insert the micro SD card **prior** to your intended recording session
* Connect the microcontroller to your computer via USB
* Open Tera Term
* Select `Serial`. The target should match the hardware being used (e.g., `Arduino Uno` when using the air pressure sensor)

![Tera Term Boot Up Screen](https://github.com/DallasFormulaRacing/DataAcquisition2.0/blob/develop/Images/TeraTerm_BootUp.png)

* Select `OK`
* You will immediately see sensor readings output to the screen

![Tera Term Sample Output](https://github.com/DallasFormulaRacing/DataAcquisition2.0/blob/develop/Images/TeraTerm_SampleOutput.png)
