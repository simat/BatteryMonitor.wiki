There are a number of generic Bluetooth BMS units based around the TI BQ76940 BMS controller with a number of different configurations. I am not sure if they are manufactured by one or a number of different manufacturers. The thing they have in common is that they can be used with an Android app called xiaoxiang and with a Windows program called JBDTools.

I have reverse engineered the communication protocol, the details are [here](https://github.com/simat/BatteryMonitor/wiki/Generic-Chinese-Bluetooth-BMS-communication-protocol) for those that are interested.

To use my BMS software with this board use this line in the [files] section of the config file battery.cfg
interface = 'from getbms import Rawinterface = 'from getbms import Raw''