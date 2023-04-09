Current Ideas:
* As of now the DAQ...
  * Has a logging rate
  * Always polling, and logs when the hardware interrupt timer signal fires
  * This is to ensure that the writing process is not interrupted (However, is this really important in a bare-metal approach where another thread may pre-empt over the logging thread as data is being updated?)
* Alternatively...
  * Sampling rate
  * This is ideal, as the interrupt timer would allow the daq to poll only when necessary and save power when idling
  * Log only when data has been updated (but always checking whether it has been updated)
  * Concern:
    * Say that we have a polling rate of 3 seconds
    * A single log takes 4 seconds
    * The interrupt timer will pause logging at the 3 second mark — business as usual
    * Logging is finished, 4 seconds has passed
    * Now we poll all the sensors and take a sample — an action intended to be done at the 3 second mark (note that the timestamp would be 3 seconds)
  * I suppose this could happen with the current approach. Once our list of supported sensors/interfaces grow, we should measure the run time to see if the second approach is still fairly accurate to optimize power usage a little more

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


