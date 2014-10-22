# Here is some sample output from the program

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
timestamp = '20141022221607 '  
maxvoltages = [3.306, 3.298, 3.301, 3.305, 3.309, 3.309, 3.327, 3.313, 26.49]  
minnoload = [3.306, 3.298, 3.301, 3.305, 3.309, 3.309, 3.327, 3.313, 26.49]  
minvoltages = [3.306, 3.298, 3.301, 3.305, 3.309, 3.309, 3.327, 3.313, 26.49]  
deltav = [0.029, 0.029, 0.029]  
amps = [2.6, 2.6]  
ah = [97.06, 97.06, 97.06, 0, 0.0, 0.04]  

[hour]  
timestamp = '20141022221607 '  
maxvoltages = [3.306, 3.3, 3.303, 3.307, 3.309, 3.31, 3.329, 3.314, 26.49]  
minnoload = [3.299, 3.294, 3.297, 3.302, 3.304, 3.305, 3.321, 3.305, 26.46]  
minvoltages = [3.299, 3.294, 3.297, 3.302, 3.304, 3.305, 3.321, 3.305, 26.46]  
deltav = [0.026, 0.031, 0.031]  
amps = [2.6, 7.0]  
ah = [95.98, 96.67, 97.06, 16, 0.0, 1.21]  

[currentday]  
timestamp = '20141022221607 '  
maxvoltages = [3.43, 3.442, 3.43, 3.457, 3.431, 3.441, 3.509, 3.501, 27.66]  
minnoload = [3.285, 3.284, 3.282, 3.29, 3.286, 3.284, 3.298, 3.285, 26.32]  
minvoltages = [3.245, 3.24, 3.236, 3.245, 3.227, 3.247, 3.228, 3.236, 25.95]  
deltav = [0.009, 0.082, 0.082]  
amps = [-30.1, 112.4]  
ah = [-4.77, 65.45, 102.11, 1336, -118.56, 120.45]  

[prevday]  
timestamp = '20141022000008 '  
maxvoltages = [3.363, 3.365, 3.363, 3.369, 3.366, 3.363, 3.381, 3.364, 26.94]  
minnoload = [3.259, 3.254, 3.26, 3.256, 3.256, 3.251, 3.261, 3.255, 26.11]  
minvoltages = [3.194, 3.196, 3.18, 3.195, 3.172, 3.197, 3.198, 3.177, 25.53]  
deltav = [0.007, 0.035, 0.035]  
amps = [-25.6, 113.9]  
ah = [71.18, 141.53, 210.18, 1440, -150.74, 45.36]  

[monthtodate]  
timestamp = '20141022221607 '  
maxvoltages = [3.43, 3.442, 3.43, 3.457, 3.431, 3.441, 3.509, 3.501, 27.66]  
minnoload = [3.235, 3.231, 3.235, 3.236, 3.239, 3.237, 3.248, 3.233, 25.92]  
minvoltages = [3.114, 3.112, 3.093, 3.11, 3.078, 3.119, 3.117, 3.095, 24.86]  
deltav = [0.004, 0.082, 0.082]  
amps = [-30.7, 173.9]  
ah = [-4.77, 108.33, 210.18, 11640, -355.1, 273.94]  

[yeartodate]  
timestamp = '20141022221607 '  
maxvoltages = [3.43, 3.442, 3.43, 3.457, 3.431, 3.441, 3.509, 3.501, 27.66]  
minnoload = [3.235, 3.231, 3.235, 3.236, 3.239, 3.237, 3.248, 3.233, 25.92]  
minvoltages = [3.114, 3.112, 3.093, 3.11, 3.078, 3.119, 3.117, 3.095, 24.86]  
deltav = [0.004, 0.082, 0.082]  
amps = [-30.7, 173.9]  
ah = [-4.77, 108.33, 210.18, 11640, -355.1, 273.94]  

[alltime]  
timestamp = '20141022221607 '  
maxvoltages = [3.43, 3.442, 3.43, 3.457, 3.431, 3.441, 3.509, 3.501, 27.66]  
minnoload = [3.235, 3.231, 3.235, 3.236, 3.239, 3.237, 3.248, 3.233, 25.92]  
minvoltages = [3.114, 3.112, 3.093, 3.11, 3.078, 3.119, 3.117, 3.095, 24.86]  
deltav = [0.004, 0.082, 0.082]  
amps = [-30.7, 173.9]  
ah = [-4.77, 108.33, 210.18, 11640, -355.1, 273.94]  

**maxvoltages** is the maximum voltage measured over the time period of each cell and the pack as a whole   
**minnoload** is the minimum voltage measured over the time period of each cell and the pack as a whole with a load of less than 10A  
**minvoltages** is the minimum voltage measured over the time period for each cell and the pack as a whole  
**deltav** is the difference in voltage between the highest and lowest cell in mV measured over the time period, the first reading is the lowest difference, the second in the maximum difference with a load less than 10A, the third is the maximum difference  
**amps** is the maximum charge and maximum discharge current measured over the time period, negative is charge  
**ah** is the DOD of the battery in Ah measured over the time period, my pack has a nominal rating of 360Ah, the first figure is the lowest DOD, with 0 being 'full', the second figure if the average DOD over the period, the third figure if the maximum DOD (360 should be empty), the forth figure is the number of samples the average is taken over, the fith figure is the total charge in Ah, the sixth figure is the total discharge in Ah. There is a minute between samples.  

I am now doing some hardware filtering so the large AC deltav voltages have dissapeared

### Sample Daily Summary statistics

('timestamp', "'20141021000009 '")  
('maxvoltages', '[3.333, 3.339, 3.337, 3.341, 3.341, 3.332, 3.352, 3.337, 26.74]')  
('minnoload', '[3.235, 3.231, 3.235, 3.236, 3.239, 3.237, 3.248, 3.236, 25.92]')  
('minvoltages', '[3.114, 3.112, 3.093, 3.11, 3.078, 3.119, 3.117, 3.095, 24.86]')  
('deltav', '[0.006, 0.036, 0.041]')  
('amps', '[-30.6, 169.2]')  
('ah', '[164.63, 179.75, 195.61, 1400, -42.22, 48.33]')  

('timestamp', "'20141022000008 '")  
('maxvoltages', '[3.363, 3.365, 3.363, 3.369, 3.366, 3.363, 3.381, 3.364, 26.94]')  
('minnoload', '[3.259, 3.254, 3.26, 3.256, 3.256, 3.251, 3.261, 3.255, 26.11]')  
('minvoltages', '[3.194, 3.196, 3.18, 3.195, 3.172, 3.197, 3.198, 3.177, 25.53]')  
('deltav', '[0.007, 0.035, 0.035]')  
('amps', '[-25.6, 113.9]')  
('ah', '[71.18, 141.53, 210.18, 1440, -150.74, 45.36]')  

The format is the same as the summary data

The program also produces a monthly and yearly summary file
