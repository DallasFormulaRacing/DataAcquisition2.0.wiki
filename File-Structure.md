```mermaid
flowchart LR
    %% Colors %%
    classDef blue fill:#66deff,stroke:#000,color:#000
    classDef green fill:#6ad98b,stroke:#000,color:#000
    classDef yellow fill:#f2d994,stroke:#000,color:#000

    root["DataAcquisition2.0"]-->DAQ_System("DAQ_System")
    root-->Docs("Docs");
    root-->Images("Images")
    root-->Sensor_Prototyping("Sensor_Prototyping")

    subgraph DAQ Workspace
        direction LR
        DAQ_System:::blue-->Core("Core")
        Core-->Includes("inc")
        Core-->Source("src")
        Source-->Adapters("Adapters")
        Source-->Application("Application")
        Source-->Platform("Platform")
        Source-->DAQ_Main("main.cpp"):::green
    end

    subgraph Sensor1 Workspace
        direction LR
        Sensor1_Workspace--->Sensor1_Main("main.cpp"):::green
        Sensor1_Workspace--->Sensor1_Interface("Interface Files")
    end

    subgraph Sensor2 Workspace
        direction LR
        Sensor2_Workspace--->Sensor2_Main("main.cpp"):::green
        Sensor2_Workspace--->Sensor2_Interface("Interface Files")
    end
    Sensor_Prototyping-->Sensor1_Workspace("Sensor1"):::blue
    Sensor_Prototyping-->Sensor2_Workspace("Sensor2"):::blue

```