
Steering Team's research: `Box > 05 folder> Engineering > Steering > Projects > Tie-Rod Load Sensor > Research`

## Parts
* [Product Link](https://www.seeedstudio.com/Grove-ADC-for-Load-Cell-HX711-p-4361.html?utm_source=blog&utm_medium=blog)
* [HX711 IC Datasheet](https://cdn.sparkfun.com/assets/learn_tutorials/5/4/6/hx711F_EN.pdf)
* Each element has two strain gauges
  * One is axial
  * One is lateral
* strain gauge model numbers are 
  * MMF405199
  * MMF404956

[Library](https://github.com/bogde/HX711)

### hx711 breakdown

The hx711 is an amp and ADC combo specifically designed for load cells and strain gauges. The specific board used and the pinouts of that board can be seen below.

<img width="644" alt="hx711" src="https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/113472670/08a6f68e-237a-444e-b7d6-d147ce89a728">

The specifications of the board can be seen below:
| specs | description|
| ------------- | ------------- |
| rated voltage | 2.6V - 5.5V   |
| sample rate   | 10sps or 80sps|
|working current| 1.5mA         |
| gain          |  32/64/128    |
| ADC resolution|  24 bits      |

The hx711 returns a 24-bit ADC value ( basically change in voltage is mapped between 0 to 2<sup>24</sup> -1 This value is passed onto a microcontroller using a communication protocol that is documented on the data sheet of the hx711 but it looks something like this

<img width="973" alt="timing " src="https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/113472670/7b99650d-6537-4afa-9234-cb25c69995d8">

To convert this number back into an analog voltage difference you first need to calculate the voltage step size of the ADC which is the voltage reference/ 2<sup>ADC bit res</sup>. In this case, the voltage reference is just the voltage used in the Wheatstone bridge. from here you multiply this with the 24-bit ADC mapped value to get voltage.



### strain gauges breakdown
obtained by micro-measurements 
Currently, we have two different models
MMF404956( shear/torsional)

![CEA-06-187UV-350](https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/113472670/38ff5d86-2827-4901-9901-1b4bb6c1992b)

and MMF405199 (tee rosette)
**put a picture here for some reason I can't find one :(**


**Note:** Unlike normal strain gauges, these strain gauges come in pairs. This means that you would only need two strain gauges to make a full bridge configuration and 1 to make a half-bridge (it may be possible to make a quarter bridge but you would need to mess with the strain gauges). Micro-measurements call them rosettes despite rosettes usually being in pairs of three and tend to be in different configurations (they got weird names idk). In relation to Wheatstone bridge configurations, each strain gauge rosette would take the place of two resistors in a bridge configuration.


## Articles
* [Fundamentals](https://www.hbm.com/en/7074/strain-gauge-fundamentals/)
* [More stuff](https://www.iqsdirectory.com/articles/load-cell/strain-gauge.html)
* [Basics](https://www.hbm.com/en/6896/strain-measurement-basics/)
* [Knowledge Base](https://www.hbm.com/en/3164/tips-tricks-measurement-tasks/?product_type_no=Tips%20&%20Tricks:%20Knowledge%20Bases%20For%20Your%20Measurement%20Tasks)
* [Bridge Configurations](https://www.hbm.com/en/7163/wheatstone-bridge-circuit/)

Load Cell vs Strain Gauges
* https://learn.sparkfun.com/tutorials/getting-started-with-load-cells/all
* https://www.800loadcel.com/load-cell-and-strain-gauge-basics.html

Examples
* https://github.com/sparkfun/HX711-Load-Cell-Amplifier/tree/master
* https://www.aranacorp.com/en/force-measurement-with-arduino-and-the-hx711-module/amp/

## Plan
* Starting with linear strain gauges for the tire rods
* Calculate epsilon, the strain

## Theory of Operation
* [Constant values for metal](https://theinstrumentguru.com/gauge-factor/):
  * Gauge Factor is usually 2
  * Poisson Ratio is usually 0.3


## Linear Strain Gauges for Tie Rods
todo later

## Full Poisson Bridge for Axial Steering Column
strain gauges are in a Shear gauge/torsional gauge configuration.
Some configurations are 

**1.** This configuration is typical configuration to measure torsional strain
# 
<img width="524" alt="torsion1" src="https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/113472670/bf37731e-4caa-47f7-bf5a-2b31a6b0ca77">

**2.** This configuration is used when there is a limited amount of space to place the strain gauges

<img width="475" alt="limited space torsion" src="https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/113472670/21de8d3d-0a26-448d-8a78-41b540ab0616">

**3.** This is another configuration that can be used if you have a limited amount of space to place the strain gauges.
<img width="525" alt="torsion 2 " src="https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/113472670/f792fe34-154c-4aba-a218-78bb04eca707">

Regardless of which configuration you go with, the equation to calculate strain is the same. However, one important note is that strain gauges measure the stain in relation to where to strain gauges themselves are located. This means that despite all these three configurations having the same equation the potential reading can be different(i.e you have a non-uniform torsional load on the beam/bar). 


## Future Consideration
* hx711 sample rate is hard-wired to 10hz desoldering rate pin from GND and shorting it to Vcc could improve sample rate to 80hz.
* Initial voltage balancing/nulling circuit: http://elektron.pol.lublin.pl/elekp/ap_notes/ni_an078_strain_gauge_meas.pdf> 