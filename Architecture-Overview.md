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
Class01 <|-- AveryLongClass : Cool
<<Interface>> Class01
Class09 --> C2 : Where am I?
Class09 --* C3
Class09 --|> Class07
Class07 : equals()
Class07 : Object[] elementData
Class01 : size()
Class01 : int chimp
Class01 : int gorilla
class Class10 {
  <<service>>
  int id
  size()
}
```