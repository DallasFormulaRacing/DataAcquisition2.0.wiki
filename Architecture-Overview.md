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
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```