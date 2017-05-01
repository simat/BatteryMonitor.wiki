# Accessing Information via a Web Browser

There are two webpages that display the battery information via a web browser.
### battery.php:
Displays the summary file in plain text [Battery Summary Sample](https://rawgit.com/simat/BatteryMonitor/master/html/SampleBattery.html)
### batday.php:
Displays a running summary of the current battery state and daily battery statistics. A sample of the page can be found here [Batday Sample](https://rawgit.com/simat/BatteryMonitor/master/html/SampleBatday.html)

The yellow block is a representation of the battery pack. The cell number and cell voltages are listed for each cell. The top voltage is the maximum cell voltage for the day, the second from the top is the maximum no charge cell voltage, the middle number is the current cell voltage, the second from the bottom is the minimum no load voltage and the bottom number is the lowest cell voltage for the day. Numbers in bold and slightly larger are the highest cell voltage, numbers in italics and smaller are the lowest cell voltage. If an individual cell is coloured red it means the cell voltage is too high (currently hard coded at 3.6 volts), if coloured fuchsia(light purple) it means the voltage is too low (currently hard coded at 3.0 volts)