## Digital Sensor Integration Process
This is a summary of how the digital accelerometer sensor was incorporated into the Data Acquisition (DAQ) System. Before starting make sure that you understand how a sensor works, what it measures, and how it should react. You should have an idea on how to test it and validate its output. 
* Find an Arduino library
  * The easiest way to test a sensor is on an Arduino since libraries are easy to find and use. 
* Verify that the sensor works
  * Run the Arduino to read the sensor and verify its values. Ask the following questions when your using the sensor and don’t just assume it works perfectly.
    * Does the sensor output a readable value?
      * (Yes) Move on.
      * (No) Find a way to convert from raw data to readable data.
    * Does it follow the operational theory of the sensor?
      * (Yes) Move on.
      * (No) Find out what is wrong with the sensor or find a way to correct the sensor data.
    * Is there any other discrepancy with the sensor’s operation?
      * This may include value drift, cold-start issues, etc.
      * Don’t be afraid to ask for help because someone else has probably found a way to deal with these issues.
      * This step may take hours of running the sensor and verifying the data.
* Move sensor to STM-32 or other data acquisition microcontroller
  * Why STM-32?
    * The Arduino is a great platform for learning and is very easy to use making it a great tool for testing sensors, however it is not sustainable running as many sensors as we have on the car. This means that we need to make the sensor work with the STM-32 since it has far more outputs. This process may take longer than the integration for the Arduino.
  * Find a library for the sensor.
    * Once you find a library, you must either make a main program or use an example one. 
  * Make a main program for the library.
    * In the main program, use the library and functions from the library to read the data from the sensor.
    * Use generic but descriptive names for variables, make sure anyone can read the program and know what is going on.
    * This main program should initialize the sensor, create any variables used to store the data, then run a loop where it grabs the sensor data and outputs it to the serial monitor.
  * Verify the data.
    * Just like with the Arduino, you should ask the same questions to verify the sensor data. This may include talking to the subteam using the data and asking them if it is the data they want.
    * Make sure the data can be properly interpreted.
  * Show to embedded team lead
* Clean library code
  * Why?
    * Libraries tend to have more functions than we need and due to the limited storage of the STM-32, it may be necessary to remove unnecessary or unused code from the libraries.
  * Determine which functions are necessary
    * Functions take up the most space so ask whatever subteam you are working with which functions they need or use your own judgement to decide if it is necessary for the team.
    * Check which functions are dependent on other functions. Even if you do not think that a function is necessary, another may determine it.
    * Once you know which ones you need and don’t need, delete anything you do not need.
    * If some functions aren’t written as efficiently as they could, change it so that it runs better.
    * Always remember to test after removing functions to make sure you did not remove any dependencies.
* Do more data evaluation
  * Check the data output again so that any changes you made to the program broke the program. 
  * Use this as a chance to check the output of the sensor, check to make sure that it always outputs the same value under the same conditions. If there is any discrepancy, ask for help or determine it yourself.


## Example: Integrating the Accelerometer
* Found a library that worked for the Arduino off the internet. 
* We proved that it worked properly by proving that changing the axis of gravity changed the vector read by the sensor and that accelerating the sensor caused a change in overall magnitude. It was then verified by comparing it to a phone accelerometer.
  * The library easily read from the sensor and output a readable value that followed the theory for the sensor.
* Found an STM-32 library for the sensor.
  * Problem: It did not include an example main function for how the sensor was used.
    * Solution: we created a main function based on the Arduino and STM-32 library which utilized the functions built into the STM library to properly initialize the device and communicate with it.
  * Problem: code only outputs raw data.
    * Solution: we created a program that averaged the magnitude of the sensor output for a period where it was not touched to find a correcting factor that would theoretically translate to 1.0G. After the program ran for several minutes, the average value for 1.0G was 1024. From there we implemented a function that would correct the raw output, dividing the raw output by 1024 to convert to our desired units.
    * This solution was then tested by comparing the data read by the accelerometer to the data read from an iPhone accelerometer. This proved to us that our program read the right information.
  * Problem: testing the sensor another day for drift, we found that the average output that day was less than when we first started testing than after running the accelerometer for a few minutes. 
    * This problem showed us that our initial tests of a correction value would not always work.
    * Solution: because the correction value could change due to unknown external and internal conditions, it was decided that the sensor would need to be recalibrated during start-up and after running for certain periods of time. 
      * The calibration function was created by taking the idea that an average of data taken for 100 loops while the DAQ or sensor was restarted could be used as a correction value. If the minimum and maximum values of those samples had a deviation above 0.1G then the data would be thrown out on the assumption that the accelerometer is moving, and the calculated gravitational correction factor is incorrect. The calculated factor will then be thrown out and a predetermined one will be used. 
      * This value would then be divided from the raw data as a conversion factor to G-force.
  * After these problems were fixed, testing under different conditions returned similar output data meaning that the sensor functioned properly and we moved towards cleaning the code.
* We cleaned the library, removing unnecessary functions.
  * Note: before removing a function, make sure that no other functions rely on it to work, otherwise it will create an error. With each function you remove, you should test after removing each function so that you do not create any errors.
* Data verification proved that our program read the data we wanted.
