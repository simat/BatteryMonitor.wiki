# Welcome to the BatteryMonitor Project

This project is an Open Source hardware and software project to monitor and log individual battery cell voltages, current from multiple sources and loads, calculate power generated and consumed by each source and load and keep track of battery SOC. The software can also generate alarm outputs, control external loads and send control other equipment. All the inputs and outputs are configured via a configuration file so that special code is not needed for different configurations.  I have also written some webpages to display battery information on any web browser via the internet.

Information on battery data that can be accessed via a web browser is [here](https://github.com/simat/BatteryMonitor/wiki/Web-Browser-Code) 

Some sample output from the program can be found [here](https://github.com/simat/BatteryMonitor/wiki/Sample-Output)
 
The software can get data input and output commands to/from multiple sources at the same time. I currently have interface modules for
1. Generic Chinese bluetooth BMS in a variety of configurations and suppliers  [like this](https://www.aliexpress.com/item/48V-Smart-bluetooth-BMS-system-with-30A-discharge-current-for-54-6V-Battery-system-E-Bike/32733414980.html?traffic_analysisId=recommend_3035_null_null_null&scm=1007.13338.80878.000000000000000&pvid=35b4beeb-f901-45f7-88fa-ab6a7c0def53&tpp=1). See [here](https://github.com/simat/BatteryMonitor/wiki/Generic-Chinese-Bluetooth-BMS-unit-as-data-input) for details on how to set this up.

2. Hardware that I have designed using the Texas Instruments ADS1115. Details of this can be found [here](https://github.com/simat/BatteryMonitor/wiki/Hardware-Design-using-TI-ADS1115-analog-to-digital-converters)

1. The Voltronic/Axpert/PIP inverter/chargers. Details on how to set this up can be found [here](https://github.com/simat/BatteryMonitor/wiki/Voltronic-Axpert-PIP-inverter-chargers-&-Generic-Chinese-bluetooth-BMS)

If you want to ask a question, leave some feedback, ask for a new feature or improvement, or make a suggestion use the [Issues](https://github.com/simat/BatteryMonitor/issues) tool of this website