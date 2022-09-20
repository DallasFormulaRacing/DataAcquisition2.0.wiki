To enable line-by-line debugging, do the following:
* Navigate to `DataAcquisition2.0/mbed-os/tools/profiles/debug.json`
* Under `ARMC6.common`, you will see the line: `"-c", "--target=arm-arm-none-eabi", "-mthumb", "-g", "-O1"`
* Change `-O0` to `-O1`

TODO: This is a change we want to keep in our repo, but not in ARM's. Should we fork Mbed? Make a separate branch dedicated to storing our project-specific changes to the submodule? Should this file be an exception to the gitignore?