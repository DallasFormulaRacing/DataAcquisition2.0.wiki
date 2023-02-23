## Overall Repo
* The `DAQ_System` folder will be the workspace intended to be the final deliverable. This is the actual codebase we are working towards.

```mermaid
flowchart LR
    %% Colors %%
    classDef blue fill:#66deff,stroke:#000,color:#000
    classDef green fill:#6ad98b,stroke:#000,color:#000
    classDef yellow fill:#f2d994,stroke:#000,color:#000

    root["DataAcquisition2.0"]--->DAQ_System("DAQ_System")
    root-->Docs("Docs");
    root-->Images("Images")

    subgraph DAQ Workspace
        direction LR
        DAQ_System:::blue
        DAQ_System-->Source("src")
        DAQ_System-->mbed-os("mbed-os")
        Source-->Application("Application")
        Source-->Adapters("Adapters")
        Source-->Platform("Platform")
        Source-->DAQ_Main("main.cpp"):::green
    end

```
#### Legend
* Blue — Root of the workspace
* Green — Main file of the workspace

## DAQ_System Workspace
```mermaid
flowchart LR
    %% Colors %%
    classDef blue fill:#66deff,stroke:#000,color:#000
    classDef green fill:#6ad98b,stroke:#000,color:#000
    classDef yellow fill:#f2d994,stroke:#000,color:#000

    direction LR
    DAQ_System:::blue
    DAQ_System--->Source("src")

    Source-->Application("Application")
    Source-->Adapters("Adapters")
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