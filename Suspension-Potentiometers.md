# 2023 Implementation
[![SLS 1322-3 Product Link](https://github.com/DallasFormulaRacing/DataAcquisition2.0/blob/develop/Images/LinPots/SLS1300_product_pic.jpg?raw=true)](https://www.activesensors.com/products/linear-position-sensors/general-purpose-linear-potentiometers)


* **Use Case**: Reading the displacement to measure measure the suspension travel and shock absorption.
* **Stakeholder**: Suspension lead

### Details
* **Model**: [SLS 1322-3](https://www.activesensors.com/products/linear-position-sensors/general-purpose-linear-potentiometers) Linear Potentiometers
  * **Retracted Mounting Distance Range**: 125 mm to 450mm
  * **Linear Function of Kilo-Ohm to Distance**: 25 kOhm + 100
  * Increases by 1 kilo-Ohm every 25 mm
  * 125 mm ~= 1 kOhm
  * 450 mm ~= 14 kOhm
* Voltage divider function based on `V_tot` = `I` * `R_tot`
  * Where `R_tot`= 14 kOhm(or measured total R)
  * The voltage divider voltage will be `V_tot` - `V_right` = `V_left`
* The signal runs on 3-4 Hz

### Pinout

|     Sensor    |      MCU      |
| ------------- | ------------- |
|      VCC      |      3.3V     |
|      GND      |      GND      |
|     Signal    | Analog Input  |

### Mounting
<img src="https://github.com/DallasFormulaRacing/DataAcquisition2.0/blob/develop/Images/LinPots/linpots_mounted.jpg?raw=true" width="700">

### Example
```C++
#include <iostream>
#include <memory>
#include "mbed.h"
#include "../ilinear_potentiometer.hpp"
#include "../linear_potentiometer_sls1322.hpp"

int main() {
    std::unique_ptr<adapter::ILinearPotentiometer> lin_pot
        = std::make_unique<adapter::LinearPotentiometer_SLS1322>(PC_0);

    while (true) {
        lin_pot->ComputeDisplacementPercentage();
        std::cout << "Displacement: " << lin_pot->GetDisplacementMillimeters() << std::endl;
    }
}
```
