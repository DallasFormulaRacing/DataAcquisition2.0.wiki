TODO: Use a circular queue (aka circular ring buffer) to overwrite the oldest data payload. However, in practice, that means we are missing a timestamp — would that be desirable?


### Implementation
* Adafruit's [guide](https://learn.adafruit.com/adafruit-microsd-spi-sdio/pinouts) details how to connect to the breakout board through either SPI or SDIO. Here, we are using SPI.
* Mbed
  * SPI communication is already handled underneath the [SDBlockDevice](https://os.mbed.com/docs/mbed-os/v6.16/apis/sdblockdevice.html)
  * Minimum file operations is handled by the [FATFileSystem](https://os.mbed.com/docs/mbed-os/v6.16/apis/fatfilesystem.html), in tandem with the `SdBlockDevice`
[![Adafruit SDIO breakout board product link](https://github.com/DallasFormulaRacing/DataAcquisition2.0/blob/develop/Images/Adafruit_SDIO_BreakoutBoard.jpeg?raw=true)](https://www.adafruit.com/product/4682)

### Example
```C++
#include <iostream>
#include <memory>
#include "../IDataLogger.hpp"
#include "../SdDataLogger.hpp"

int main() {
    char file_name[16] = "\0";
    char write_buffer[BUFFER_SIZE] = "\0";
    uint8_t status = 0;

    std::unique_ptr<application::IDataLogger> data_logger
        = std::make_unique<application::SdDataLogger>(PA_7, PA_6, PA_5, PB_6);

    // Create a unique file name
    uint8_t file_name_status = 0;
    uint8_t i = 0;
    while(file_name_status != 2) {
        snprintf(file_name, sizeof(file_name), "/fs/data%d.csv", i);
        file_name_status = data_logger->FileOpen(file_name);

        if (file_name_status != 2) {
            // File already exists
            data_logger->FileClose();
        }

        i++;
    }

    printf("Opened %s\n", file_name);

    // Write the header column names of the CSV file
    status = data_logger->FileWrite("LinPot1 (in/s), LinPot2\n");

    // Log the data
    sprintf(write_buffer_, "%f,%f\n", linpot1_data, linpot2_data);
    status = data_logger->FileWrite(write_buffer);
}
```