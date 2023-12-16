# Layered Architecture

### Application Layer
  - High-level code.
  - Will mostly consist of logic rather than nitty-gritty details.
  - Will not be constrained to a particular product.

### Adapters Layer
  - Low-level code.
  - Consists of drivers. That is, libraries to support sensors and external devices
  - Product-specific code.

### Platform Layer
  - Low-level code.
  - Access to microcontroller peripherals.
  - Platform-specific code. Such as, making use of I2C on an STM32 with the HAL library vs. on a TI microcontroller.

```mermaid
classDiagram
    class DAQ {
        bool file_is_open
        char file_name_[16]
        char write_buffer
        uint8_t status
        void Init()
        void Read()
        void Write(float timestamp, bool data_logging_enable)
    }
    link DAQ "https://github.com/DallasFormulaRacing/DataAcquisition2.0/tree/develop/DAQ_System/Source/Application/DAQ"

class IDataLogger {
    <<interface>>
    char write_buffer_;

    uint8_t Mount(BlockDevice*)*
    uint8_t Unmount()*
    uint8_t FileOpen(char*)*
    uint8_t FileClose()*
    uint8_t FileWrite(cost char*)*
    }

class SdDataLogger {
    char write_buffer_;

    uint8_t Mount(BlockDevice*)
    uint8_t Unmount()
    uint8_t FileOpen(char*)
    uint8_t FileClose()
    uint8_t FileWrite(cost char*)
}
        
class ILinear_Potentiometer {
    <<interface>> 
    GetDisplacementInches()*
    GetDisplacementMillimeters()*
    ComputeDisplacementPercentage()*
}

class LinearPotentiometer_SLS1322 {
    GetDisplacementInches()
    GetDisplacementMillimeters()
    ComputeDisplacementPercentage()
}

class Accelerometer_LSM303DLHC {
    GetAcceleration()
    ComputeAcceleration()
}

class IAccelerometer {
    <<interface>>
    GetAcceleration()*
    ComputeAcceleration()*
}

class Gyroscope_L3GD20H {
    short* GetDegreesPerSecond()
    float* GetRadiansPerSecond()
    bool ComputeAngularVelocity()
}

class IGyroscope {
    <<interface>>
    short* GetDegreesPerSecond()*
    float* GetRadiansPerSecond()*
    bool ComputeAngularVelocity()*
}
        
class ComponentInterfaceBridge {
    LinearPotentiometer* GetLinearPotentiometer(LinPotLocation location)
    SdDataLogger* GetSdDataLogger()
    DaqPinMap Pins
}

        
SdDataLogger ..|> IDataLogger   
LinearPotentiometer_SLS1322 ..|> ILinear_Potentiometer   
Accelerometer_LSM303DLHC ..|> IAccelerometer
Gyroscope_L3GD20H ..|> IGyroscope 


ComponentInterfaceBridge <|-- LinearPotentiometer_SLS1322
ComponentInterfaceBridge <|-- SdDataLogger
ComponentInterfaceBridge <|-- Accelerometer_LSM303DLHC 
ComponentInterfaceBridge <|-- Gyroscope_L3GD20H 
        
DAQ ..> ILinear_Potentiometer
DAQ ..> IDataLogger
DAQ ..> IAccelerometer
DAQ ..> IGyroscope

ComponentInterfaceBridge --o DAQ 

end
```