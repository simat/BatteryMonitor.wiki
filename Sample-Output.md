Here is some sample output from the program

### sample of realtime data sent to the terminal
20140909235931 3.276 3.272 3.274 3.273 3.274 3.275 3.274 3.274 26.21 0.004 2.3 182.52  
20140909235942 3.275 3.272 3.275 3.272 3.274 3.275 3.274 3.275 26.22 0.003 2.3 182.53  
20140909235952 3.275 3.273 3.273 3.273 3.274 3.275 3.274 3.275 26.22 0.002 2.4 182.54  
20140910000002 3.275 3.272 3.275 3.272 3.274 3.273 3.277 3.274 26.22 0.005 2.2 182.54  
20140910000012 3.275 3.272 3.274 3.273 3.273 3.276 3.274 3.276 26.22 0.004 2.2 182.55  
20140910000022 3.275 3.272 3.274 3.273 3.274 3.273 3.277 3.275 26.22 0.005 2.2 182.56  
20140910000032 3.275 3.273 3.273 3.273 3.274 3.272 3.274 3.278 26.22 0.006 2.2 182.56  
20140910000042 3.276 3.272 3.274 3.273 3.274 3.275 3.275 3.275 26.22 0.004 2.3 182.57  

First number is the datestamp, next 8 numbers are the individual cell voltages, next is the overall battery voltage, next is the voltage difference between the cells, next is the battery current and last is the SOC in ah.

### Sample Battery Summary statistics
[current]  
timestamp = '20140910000803 '  
maxvoltages = [3.276, 3.272, 3.274, 3.273, 3.274, 3.275, 3.274, 3.275, 26.22]  
minnoload = [3.276, 3.272, 3.274, 3.273, 3.274, 3.275, 3.274, 3.275, 26.22]  
minvoltages = [3.276, 3.272, 3.274, 3.273, 3.274, 3.275, 3.274, 3.275, 26.22]  
deltav = [0.004, 0.004, 0.004]  
amps = [2.4, 2.4]  
ah = [182.85, 182.85]  

[hour]  
timestamp = '20140910000803 '  
maxvoltages = [3.276, 3.273, 3.275, 3.273, 3.275, 3.276, 3.277, 3.276, 26.22]  
minnoload = [3.275, 3.272, 3.273, 3.272, 3.273, 3.273, 3.273, 3.273, 26.22]  
minvoltages = [3.275, 3.272, 3.273, 3.272, 3.273, 3.273, 3.273, 3.273, 26.22]  
deltav = [0.002, 0.005, 0.005]  
amps = [2.2, 2.4]  
ah = [182.54, 182.85]  

[currentday]  
timestamp = '20140910000803 '  
maxvoltages = [3.276, 3.273, 3.275, 3.273, 3.275, 3.276, 3.277, 3.276, 26.22]  
minnoload = [3.275, 3.272, 3.273, 3.272, 3.273, 3.273, 3.273, 3.273, 26.22]  
minvoltages = [3.275, 3.272, 3.273, 3.272, 3.273, 3.273, 3.273, 3.273, 26.22]  
deltav = [0.002, 0.005, 0.005]  
amps = [2.2, 2.4]  
ah = [182.54, 182.85]  

[prevday]  
timestamp = '20140910000002 '  
maxvoltages = [3.342, 3.345, 3.348, 3.348, 3.353, 3.344, 3.35, 3.359, 26.79]  
minnoload = [3.243, 3.236, 3.243, 3.242, 3.242, 3.24, 3.242, 3.24, 25.95]  
minvoltages = [3.166, 3.174, 3.106, 3.058, 3.053, 3.132, 3.157, 3.075, 25.4]  
deltav = [0.001, 0.044, 0.302]  
amps = [-32.8, 141.5]  
ah = [149.1, 191.52]  

[monthtodate]  
timestamp = '20140910000803 '  
maxvoltages = [3.449, 3.463, 3.451, 3.467, 3.45, 3.453, 3.48, 3.489, 27.71]  
minnoload = [3.24, 3.231, 3.215, 3.206, 3.22, 3.198, 3.211, 3.185, 25.92]  
minvoltages = [3.12, 3.122, 3.105, 3.016, 3.025, 2.978, 3.066, 2.963, 25.04]  
deltav = [0.001, 0.205, 0.344]  
amps = [-35.8, 166.5]  
ah = [-4.43, 191.52]  

[yeartodate]  
timestamp = '20140910000803 '  
maxvoltages = [3.449, 3.463, 3.451, 3.467, 3.45, 3.453, 3.48, 3.489, 27.71]  
minnoload = [3.24, 3.231, 3.215, 3.206, 3.22, 3.198, 3.211, 3.185, 25.92]  
minvoltages = [3.12, 3.122, 3.105, 3.016, 3.025, 2.978, 3.066, 2.963, 25.04]  
deltav = [0.001, 0.205, 0.344]  
amps = [-35.8, 166.5]  
ah = [-4.43, 191.52]  

[alltime]  
timestamp = '20140910000803 '  
maxvoltages = [3.449, 3.463, 3.451, 3.467, 3.45, 3.453, 3.496, 3.489, 27.71]  
minnoload = [3.24, 3.231, 3.215, 3.206, 3.22, 3.193, 3.194, 3.185, 25.92]  
minvoltages = [3.12, 3.122, 3.105, 3.016, 3.014, 2.933, 3.039, 2.963, 25.04]  
deltav = [0.001, 0.205, 0.39]  
amps = [-39.8, 200.1]  
ah = [-9.66, 191.52]  

I hope the voltage , amps, and ah readings are self explanatory, the first 'deltav' reading is the lowest variation between the cells, the second is the maximum reading with the battery discharge current less than 10 amps, the third is the maximum variation.

If you are observant you will note that there is a large variation in the 'minvoltages' data and the third 'deltav' reading. This variation i think is due to aliasing as the sampling is slow and there is a large AC component in the voltage readings when the inverter is under load. Might require more investigation and filtering. 

### Sample Daily Summary statistics

('timestamp', "'20140908000006 '")  
('maxvoltages', '[3.354, 3.353, 3.357, 3.355, 3.36, 3.401, 3.362, 3.427, 26.87]')  
('minnoload', '[3.246, 3.238, 3.243, 3.238, 3.242, 3.248, 3.25, 3.247, 25.97]')  
('minvoltages', '[3.167, 3.145, 3.105, 3.016, 3.04, 3.108, 3.15, 3.029, 25.32]')  
('deltav', '[0.001, 0.162, 0.299]')  
('amps', '[-34.1, 166.5]')  
('ah', '[108.97, 173.49]')  

('timestamp', "'20140909000004 '")  
('maxvoltages', '[3.341, 3.341, 3.343, 3.342, 3.349, 3.342, 3.345, 3.345, 26.76]')  
('minnoload', '[3.247, 3.239, 3.246, 3.244, 3.247, 3.246, 3.245, 3.242, 25.98]')  
('minvoltages', '[3.162, 3.146, 3.16, 3.077, 3.069, 3.128, 3.066, 2.963, 25.16]')  
('deltav', '[0.001, 0.016, 0.295]')  
('amps', '[-28.3, 124.6]')  
('ah', '[135.04, 172.97]')  

('timestamp', "'20140910000002 '")  
('maxvoltages', '[3.342, 3.345, 3.348, 3.348, 3.353, 3.344, 3.35, 3.359, 26.79]')  
('minnoload', '[3.243, 3.236, 3.243, 3.242, 3.242, 3.24, 3.242, 3.24, 25.95]')  
('minvoltages', '[3.166, 3.174, 3.106, 3.058, 3.053, 3.132, 3.157, 3.075, 25.4]')  
('deltav', '[0.001, 0.044, 0.302]')  
('amps', '[-32.8, 141.5]')  
('ah', '[149.1, 191.52]')  

The program also produces a monthly and yearly summary file
