TODO

HARDWARE:L3GD20H


### Example
```c++
#include <iostream>
#include <memory>
#include "mbed.h"
#include "../accelerometer_lsm303dlhc.hpp"

int main() {
    float* acceleration = nullptr;
    std::unique_ptr<adapter::IAccelerometer> accelerometer
        = std::make_unique<adapter::Accelerometer_LSM303DLHC>(I2C_SDA, I2C_SCL);

    accelerometer->init();
    std::cout << "===========New Test===========" << std::endl;

    while (true) {
        accelerometer->ComputeAcceleration();
        acceleration = accelerometer->GetAcceleration();

        //accelerometer values must be 
        std::cout << "ACC:" << 
                     "\tX: " << acceleration[0] <<
                     "\tY: " << acceleration[1] <<
                     "\tZ: " << acceleration[2] << std::endl;
        
        ThisThread::sleep_for(500ms);
    }
}
```