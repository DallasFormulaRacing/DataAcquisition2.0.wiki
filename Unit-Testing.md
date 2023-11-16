## Building the Linux Environment using Docker
Note: If on Windows, it may be best to run these commands on command prompt instead of on Git Bash

- `cd` into `./DAQ_System`
- Build the docker image using the Dockerfile:
```
docker build -t ubuntu-build-image ./Tests
```

- Using the image, create a container, start the container, and mount the volume to the project:
  - Note that this command must be used at the shared parent directory of both `Tests/` and the firmware.
```
docker run -itd --name daq-container -v .:/DAQ_System ubuntu-build-image
```

Attach the image's terminal input/output to yours:
```
docker attach daq-container
```
- The first two commands only have to be done once. Your host PC will store the docker image and docker container.
- To use the docker Linux environment in a later session, simply use the `attach` command and repeat the steps below.

## Compiling and Running Unit Tests

- `cd` into `DAQ_System/Tests` and use the python script:
```
python3 run_tests.py
```

- **Alternatively**, perform the following commands manually:
Move to the unit tests directory:
```
cd DAQ_System/Tests
```

Link dependencies:
Note that omitting `-G "Ninja"` will cause cmake to build with Make instead of Ninja — making the build process slower.
```
cmake -G "Ninja" -S . -B ./build
```

Compile tests:
```
cmake --build ./build
```

Run the resulting executable:
```
./build/daq-unit-tests
```

- You should see the following output:

![image](https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/71054319/7bfa0a22-5901-4b56-baa7-e9c8b239650a)

- When you are done, type `exit` to leave the container.
