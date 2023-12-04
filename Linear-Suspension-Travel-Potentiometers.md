* **Use Case**: Reading the displacement to measure measure the suspension travel and shock absorption.
* **Stakeholder**: Suspension lead

## Table of Contents
- [2023 Implementation: SLS 1322-3](#2023-implementation-sls-1322-3)
- [2022 Implementation: Using Mbed Library](#2022-implementation-using-mbed-library)


# 2023 Implementation: SLS 1322-3
[![SLS 1322-3 Product Link](https://github.com/DallasFormulaRacing/DataAcquisition2.0/blob/develop/Images/LinPots/SLS1300_product_pic.jpg?raw=true)](https://www.activesensors.com/products/linear-position-sensors/general-purpose-linear-potentiometers)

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

|    Sensor   |      MCU      |
|:-----------:| :-----------: |
|     VCC     |      3.3V     |
|     GND     |      GND      |
|    Signal   | Analog Input  |

### Mounting
<img src="https://github.com/DallasFormulaRacing/DataAcquisition2.0/blob/develop/Images/LinPots/linpots_mounted.jpg?raw=true" width="700">

### Example
```C++
// Standard Libraries
#include <memory>

// ST HAL Dependencies
#include "adc.h"
extern ADC_HandleTypeDef hadc1;

// DFR Custom Dependencies
#include "app.hpp"
#include "Sensor/LinearPotentiometer/ilinear_potentiometer.hpp"
#include "Sensor/LinearPotentiometer/sls1322.hpp"

void cppMain() {
	std::unique_ptr<sensor::ILinearPotentiometer> lin_pot(nullptr);
	lin_pot = std::make_unique<sensor::SLS1322>(hadc1);

	float displacement_inches = 0.0f;
	displacement_inches = lin_pot->DisplacementInches();
}
```

### CubeMX Settings
Per analog pin:
- Enable the anlog channel, such as `IN0` (channel 0)
- Continuous conversion: `Enabled`

# 2022 Implementation: Using Mbed Library
The below example relies on the Mbed library. This project has moved to using only STM's HAL and no longer supports firmware component written with Mbed.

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
