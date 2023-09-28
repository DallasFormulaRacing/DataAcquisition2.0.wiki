# Layered Architecture

### Application Layer
* High-level code
* Will mostly consist of logic rather than nitty-gritty details
* Will not be constrained to a particular product

### Adapters Layer
* Low-level code
* Consists of anything requiring a connection or port to the outside world
* Will consist of libraries to easily make use of the sensors and external devices
* **Product-specific** code

### Platform Layer
* Low-level code
* The components defined in the previous two layers will be put together here, and called from main.cpp
* May consist of anything that is very low-level (e.g., peripherals)
* **Platform-dependent** code in respect to the microcontroller board or microprocessor (although, ST's HAL & ARM's Mbed libraries should take care of most of this)

```mermaid
    classDiagram
        namespace application{
            class DAQ{
                +bool file_is_open
                +char file_name_[16]
                +char write_buffer
                +uint8_t status
                +void Init()
                +void Read()
                +void Write(float timestamp, bool data_logging_enable)
            }
            class IDataLogger{
                <<interface>>
                +char write_buffer_;

                +uint8_t Mount(BlockDevice*)*
                +uint8_t Unmount()*
                +uint8_t FileOpen(char*)*
                +uint8_t FileClose()*
                +uint8_t FileWrite(cost char*)*
            }
            class SdDataLogger{
                +char write_buffer_;
                -SDBlockDevice block_device_
                -FATFileSystem file_system_(fs)
                -FILE* data_file_

                +uint8_t Mount(BlockDevice*)
                +uint8_t Unmount()
                +uint8_t FileOpen(char*)
                +uint8_t FileClose()
                +uint8_t FileWrite(cost char*)
            }
        }
        namespace adapter{
            class ILinear_Potentiometer{
                <<interface>> 
                +GetDisplacementInches()*
                +GetDisplacementMillimeters()*
                +ComputeDisplacementPercentage()*
            }
            class LinearPotentiometer_SLS1322{
                +GetDisplacementInches()
                +GetDisplacementMillimeters()
                +ComputeDisplacementPercentage()

                -AnalogIn analog_input_monitor_;
                -float displacement_percentage
                -constant uint16_t kAnalogRange
                -constant uint16_t kMaxLengthInches
                -constant float kMaxLengthMillimeters
            }
        }
        
        namespace platform{
            class ComponentInterfaceBridge {
                +LinearPotentiometer* GetLinearPotentiometer(LinPotLocation location)
                +SdDataLogger* GetSdDataLogger()
                -DaqPin Map Pins
            }
        }
    
        SdDataLogger ..|> IDataLogger   
        LinearPotentiometer_SLS1322 ..|> ILinear_Potentiometer   

        ComponentInterfaceBridge <|-- LinearPotentiometer_SLS1322
        ComponentInterfaceBridge <|-- SdDataLogger
        
        DAQ ..> ILinear_Potentiometer
        DAQ ..> IDataLogger

        ComponentInterfaceBridge --o DAQ
'end'
```