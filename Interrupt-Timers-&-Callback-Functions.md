# 2023 Implementation
* Relies on classes provided by Mbed
* Generates a hardware interrupt signal to perform a callback function (or, ISR)

### One-Shot Timer
* Expires once
* Does not reload and recur
* Uses Mbed's [Timeout class](https://os.mbed.com/docs/mbed-os/v6.15/apis/timeout.html)
  * Low-power, smaller resolution alternative: [LowPowerTimeout class](https://os.mbed.com/docs/mbed-os/v6.15/apis/lowpowertimeout.html)
```c++
using OneShotTimer = Timeout;

int num = 0;

void increment_num() {
    num++;
}

int main() {
    OneShotTimer timer;
    timer.attach(&increment_num, 3s);
    
    while (true) {
        std::cout << num << std::endl;
        ThisThread::sleep_for(500ms);
    }
}
```

### Auto-Reload Timer
* Expires repeatedly
* Immediately restarts itself
* Uses Mbed's [Ticker class](https://os.mbed.com/docs/mbed-os/v6.15/apis/ticker.html)
  * Low-power, smaller resolution alternative: [LowPowerTicker](https://os.mbed.com/docs/mbed-os/v6.15/apis/lowpowerticker.html)
```c++
using AutoReloadTimer = Ticker;

int num = 0;

void increment_num() {
    num++;
}

int main() {
    AutoReloadTimer timer;
    timer.attach(&increment_num, 3s);
    
    while (true) {
        std::cout << num << std::endl;
        ThisThread::sleep_for(500ms);
    }
}
```