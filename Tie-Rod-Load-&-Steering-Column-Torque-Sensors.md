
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
* Using Shear gauges

## Future Consideration
* Initial voltage balancing/nulling circuit: http://elektron.pol.lublin.pl/elekp/ap_notes/ni_an078_strain_gauge_meas.pdf