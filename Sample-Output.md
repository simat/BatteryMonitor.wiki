# Here is some sample output from the program

### sample of realtime data sent to the terminal
20150705191102 3.319 3.321 3.324 3.315 3.326 3.320 3.327 3.328 26.54 0.013 4.0 0.3 58.78  
20150705191112 3.321 3.321 3.325 3.315 3.326 3.321 3.322 3.332 26.54 0.017 4.0 0.3 58.79  
20150705191122 3.321 3.321 3.325 3.315 3.327 3.320 3.323 3.330 26.54 0.015 3.9 0.3 58.81  
20150705191133 3.321 3.321 3.325 3.315 3.324 3.323 3.324 3.329 26.54 0.014 3.9 0.3 58.82  
20150705191143 3.321 3.321 3.325 3.315 3.328 3.319 3.325 3.331 26.54 0.016 3.9 0.3 58.83  
20150705191153 3.320 3.322 3.325 3.316 3.322 3.326 3.315 3.335 26.54 0.02 3.9 0.3 58.84  
20150705191203 3.320 3.322 3.325 3.315 3.325 3.321 3.320 3.333 26.54 0.018 4.0 0.3 58.85  
20150705191213 3.321 3.321 3.326 3.314 3.328 3.320 3.328 3.328 26.54 0.014 4.0 0.3 58.86  
20150705191223 3.320 3.322 3.326 3.314 3.327 3.320 3.323 3.330 26.54 0.016 4.1 0.3 58.87  
20150705191233 3.321 3.322 3.324 3.316 3.326 3.320 3.329 3.325 26.54 0.013 4.0 0.3 58.88  
20150705191243 3.321 3.321 3.326 3.315 3.326 3.322 3.324 3.331 26.55 0.016 4.0 0.3 58.89  
20150705191253 3.321 3.322 3.325 3.315 3.327 3.321 3.323 3.330 26.54 0.015 4.0 0.3 58.91  

First number is the datestamp, next 8 numbers are the individual cell voltages, next is the overall battery voltage, next is the voltage difference between the cells, next is the battery current, next is the load current and last is the SOC in ah.

### Sample Battery Summary statistics

[current]
timestamp = '20150705185209 '  
maxvoltages = [3.321, 3.325, 3.327, 3.317, 3.329, 3.322, 3.33, 3.33, 26.56]  
minnoload = [3.321, 3.325, 3.327, 3.317, 3.329, 3.322, 3.33, 3.33, 26.56]  
minvoltages = [3.321, 3.325, 3.327, 3.317, 3.329, 3.322, 3.33, 3.33, 26.56]  
deltav = [0.013, 0.013, 0.013]  
amps = [3.9, 3.9, 0.3]  
ah = [56.83, 56.83, 56.83, 0, 0.0, 0.07, 0.0]  
dod = [56.86, 56.86, 56.86, 6]  
power = [0.0, 0.001743, 0.00013, 0.001873]  

[hour]  
timestamp = '20150705185209 '  
maxvoltages = [3.328, 3.332, 3.333, 3.326, 3.332, 3.332, 3.333, 3.342, 26.61]  
minnoload = [3.301, 3.32, 3.322, 3.313, 3.322, 3.315, 3.31, 3.322, 26.52]  
minvoltages = [3.301, 3.32, 3.322, 3.313, 3.322, 3.315, 3.31, 3.322, 26.52]  
deltav = [0.01, 0.029, 0.029]  
amps = [1.8, 8.3, 0.2]  
ah = [50.78, 55.041364, 56.83, 44, 0.0, 3.96, 0.02]  
dod = [52.62, 55.059999, 56.86, 6]  
power = [0.0, 0.104836, 0.005526, 0.109443]  

[currentday]  
timestamp = '20150705185209 '  
maxvoltages = [3.379, 3.384, 3.386, 3.38, 3.394, 3.383, 3.391, 3.391, 27.04]  
minnoload = [3.264, 3.266, 3.269, 3.261, 3.273, 3.269, 3.274, 3.275, 26.11]  
minvoltages = [3.211, 3.208, 3.206, 3.2, 3.204, 3.218, 3.212, 3.214, 25.65]  
deltav = [0.006, 0.032, 0.032]  
amps = [-31.2, 97.3, -31.9]  
ah = [42.66, 70.011576, 91.0, 1121, -61.64, 47.11, -85.98]  
dod = [44.33, 70.913231, 92.01, 6]  
power = [-1.585612, 1.136182, -2.252835, 0.109443]  

[prevday]  
timestamp = 20150705000008  
maxvoltages = [3.383, 3.386, 3.388, 3.383, 3.395, 3.385, 3.396, 3.395, 27.06]  
minnoload = [3.267, 3.27, 3.272, 3.264, 3.273, 3.272, 3.273, 3.282, 26.13]  
minvoltages = [3.237, 3.237, 3.237, 3.231, 3.232, 3.239, 3.232, 3.241, 25.87]  
deltav = [0.006, 0.042, 0.042]  
amps = [-33.9, 79.2, -32.6]  
ah = [32.28, 60.573353, 85.27, 1440, -59.14, 52.72, -143.68]  
dod = [44.71, 72.355061, 96.85, 5]  
power = [-1.554884, 1.314427, -1.842054, 0]  

[monthtodate]  
timestamp = '20150705185209 '  
maxvoltages = [3.384, 3.388, 3.388, 3.383, 3.395, 3.385, 3.396, 3.395, 27.06]  
minnoload = [3.264, 3.266, 3.269, 3.261, 3.273, 3.269, 3.273, 3.263, 26.11]  
minvoltages = [3.211, 3.208, 3.206, 3.2, 3.204, 3.218, 3.212, 3.214, 25.65]  
deltav = [0.006, 0.084, 0.084]  
amps = [-33.9, 121.2, -34.1]  
ah = [26.83, 56.983225, 91.0, 6881, -259.19, 281.94, -635.24]  
dod = [30.4, 64.104976, 96.85, 6]  
power = [-6.762457, 7.033548, -9.325694, 0.109443]  

[yeartodate]  
timestamp = '20150705185209 '  
maxvoltages = [3.687, 3.634, 3.693, 3.685, 3.658, 3.773, 3.796, 3.809, 29.51]  
minnoload = [3.17, 3.154, 3.171, 3.162, 3.172, 3.176, 3.175, 3.177, 25.36]  
minvoltages = [3.071, 3.045, 3.064, 3.048, 3.041, 3.09, 3.054, 3.078, 24.49]  
deltav = [0.001, 0.262, 0.262]  
amps = [-41.2, 225.7, -34.1]  
ah = [-27.08, 99.673659, 296.45, 263456, -14534.74, 14258.6, -1902.75]  
dod = [-13.22, 100.237898, 296.45, 10]  
power = [-19.300532, 16.849757, -22.754614, 0.109443]  

[alltime]  
timestamp = '20150705185209 '  
maxvoltages = [3.687, 3.634, 3.693, 3.685, 3.658, 3.773, 3.796, 3.809, 29.51]  
minnoload = [3.17, 3.099, 3.171, 3.162, 3.172, 3.176, 3.175, 2.584, 25.36]  
minvoltages = [3.071, 3.045, 3.064, 3.048, 3.041, 3.09, 3.054, 2.584, 24.49]  
deltav = [0.001, 0.748, 0.748]  
amps = [-41.2, 245.7, -34.1]  
ah = [-27.08, 97.401843, 296.45, 310529, -17097.75, 16840.5, -1902.75]  
dod = [-13.22, 97.880642, 296.45, 10]  
power = [-19.300532, 16.849757, -22.754614, 0.109443]  


**maxvoltages** is the maximum voltage measured over the time period of each cell and the pack as a whole   
**minnoload** is the minimum voltage measured over the time period of each cell and the pack as a whole with a load of less than 10A  
**minvoltages** is the minimum voltage measured over the time period for each cell and the pack as a whole  
**deltav** is the difference in voltage between the highest and lowest cell in mV measured over the time period, the first reading is the lowest difference, the second in the maximum difference with a load less than 10A, the third is the maximum difference  
**amps** is the data about current measured over the time period, the first figure is the maximum charge current, the second is the maximum discharge current and the third figure is the load current  
**ah** is the raw DOD of the battery in Ah measured over the time period, my pack has a nominal rating of 360Ah, the first figure is the lowest DOD, with 0 being 'full', the second figure if the average DOD over the period, the third figure if the maximum DOD (360 should be empty), the forth figure is the number of samples the average is taken over, the fifth figure is the total charge in Ah, the sixth figure is the total discharge in Ah, the seventh figure is the total charge going to the load. There is a minute between samples.  
**dod** is the DOD of the battery adjusted for battery efficiency losses. The first figure is the lowest DOD, with 0 being 'full', the second figure if the average DOD over the period, the third figure if the maximum DOD, the forth figure is the time since the battery was full in days  
**power** first figure is the power going into the battery over the period, the second figure is the power drawn from the battery over the period, the third figure is the power generated by external sources over the period, the last figure is the power going to the load over the period. 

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
