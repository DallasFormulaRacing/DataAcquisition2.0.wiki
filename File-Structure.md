## Overall Repo
* `DAQ_System` folder will be the workspace intended to be the final deliverable. This is the actual codebase we are working towards.
* The `Sensor_Prototyping` folder will be a nest of workspaces, one for each sensor or external device. It was opted for this approach to help maintain each individual workspace as we first start interfacing with external devices without having a plethora of repositories.

```mermaid
flowchart LR
    %% Colors %%
    classDef blue fill:#66deff,stroke:#000,color:#000
    classDef green fill:#6ad98b,stroke:#000,color:#000
    classDef yellow fill:#f2d994,stroke:#000,color:#000

    root["DataAcquisition2.0"]--->DAQ_System("DAQ_System")
    root-->Docs("Docs");
    root-->Images("Images")
    root-->Sensor_Prototyping("Sensor_Prototyping")

    subgraph DAQ Workspace
        direction LR
        DAQ_System:::blue
        DAQ_System-->Includes("inc")
        DAQ_System-->Source("src")
        Source-->Adapters("Adapters")
        Source-->Application("Application")
        Source-->Platform("Platform")
        Source-->DAQ_Main("main.cpp"):::green
    end

    Sensor_Prototyping-->Sensor1_Workspace("Sensor1"):::blue
    Sensor_Prototyping-->Sensor2_Workspace("Sensor2"):::blue
    
    subgraph Sensor1 Workspace
        direction LR
        Sensor1_Workspace-->Sensor1_Includes("inc")
        Sensor1_Workspace-->Sensor1_Source("src")
        Sensor1_Source-->Sensor1_Main("main.cpp"):::green
        Sensor1_Source-->Sensor1_Interface("Interface Files")
    end

    subgraph Sensor2 Workspace
        direction LR
        Sensor2_Workspace-->Sensor2_Includes("inc")
        Sensor2_Workspace-->Sensor2_Source("src")
        Sensor2_Workspace--->Sensor2_Main("main.cpp"):::green
        Sensor2_Workspace--->Sensor2_Interface("Interface Files")
    end
    

```
#### Legend
* Blue — Root of the workspace
* Green — Main file of the workspace

## DAQ_System Workspace
* In favor of creating robust, re-usable code, we will have hierarchy of layers:
  * Adapters Layer
    * Consists of anything requiring a connection or port to the outside world
    * Will consist of libraries to easily make use of the sensors and external devices
    * **Product-specific** code
  * Application Layer
    * Code from a high-level view
    * Will mostly consist of logic rather than nitty-gritty details
    * Will **not** be constrained to a particular product. Instead, it will support the libraries, provided that the "interfaces" are implemented (e.g., a variety of LEDs, not just one)
  * Platform Layer
    * The components defined the previous two layers will be put together here, and called from `main.cpp`
    * May consist of anything that is very low-level (e.g., peripherals)
    * **Platform-dependent** code in respect to the microcontroller board (although, ST's HAL & ARM's Mbed libraries should take care of most of this)

```mermaid
flowchart LR
    %% Colors %%
    classDef blue fill:#66deff,stroke:#000,color:#000
    classDef green fill:#6ad98b,stroke:#000,color:#000
    classDef yellow fill:#f2d994,stroke:#000,color:#000

    

    direction LR
    DAQ_System:::blue
    DAQ_System-->Includes("inc")
    DAQ_System--->Source("src")

    Source-->Adapters("Adapters")
    Source-->Application("Application")
    Source-->Platform("Platform")
    Source-->DAQ_Main("main.cpp"):::green
    
    Adapters-->Adapters_Interfaces("Interfaces")
    Adapters-->Adapters_LED("LED_Model_xxx")-->Adapters_LED_Lib("LED Low-Level (Library) Code"):::yellow
    Adapters-->Adapters_Utilities("Utilites")

    Application-->Application_Interfaces("Interfaces")
    Application-->Application_LED("LED")-->Application_LED_High_Level("LED High-Level (Behavior) Code"):::yellow
    Application-->Application_Utilities("Utilites")
    

    Platform-->Component_Assembly("Component Assembly Code"):::yellow
    Platform-->Platform_Dependent_Code("Platform (Board) Dependent Code"):::yellow
    Platform-->Peripherals("Peripherals"):::yellow

```

#### Legend
* Blue — Root of the workspace
* Green — Main file of the workspace
* Yellow — Key differences among the layers of code