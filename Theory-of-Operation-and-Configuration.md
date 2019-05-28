### Design Principles
The core of the software is designed so that configuration and customising is done within one config file **battery.cfg** rather than by having multiple versions of the software.

Interfacing to different hardware is done via software drivers, currently I have written drivers for
**Raspberry Pi** pi.py
**TI ADS1115 Analog to digital converters** ads1115.py
**Generic Chinese Bluetooth BMS** bms.py
**PIP4048 and PIP5048 Inverter/ChargeController/Charger** pip.py

### Configuration
See this page for details on the configuration file

### Error and exception handling
As this software monitors and can provide secondary protection to a battery and equipment that can be damaged or even worse catch fire if something goes wrong it is very important that there are multiple levels of error and exception handling.

**!!!WARNING!!! although I have made every effort to make this code is failsafe I do not guarantee that it is failsafe or FIT FOR A PARTICULAR PURPOSE as per the GNU General Public License. It is up to you to test that this software works in your particular configuration and take whatever measures that are necessary to make sure that failure of this software will not result in damage to the equipment that it monitors or controls.**

If an error or exception occurs the software will log the event via the Python "logging facility" which can log to a log file and even send emails or other notifications. Code for the logging is in **logger.py**. 