# 2023 Implementation
TODO: Build a diagram

### State: Init
* Booting up
* Interface pointers statically declared and assigned through Bridge class
* Configure all necessary settings
	

### State: Standby
* Start sampling
* Everything is already pre-configured up to this point
* Future goal: put components in sleep mode to save power


### State: Operating
* Writing to SD Card
* `Operating::Enter()` - Attempt to create SD card
* `Operating::Sampling()`
  * Continuously sampling
  * Logging upon signal of auto-reload timer
  * If signaled to stop by the user, go to Standby


