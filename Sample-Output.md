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
timestamp = '20141008182806 '  
maxvoltages = [3.27, 3.269, 3.268, 3.273, 3.271, 3.269, 3.286, 3.273, 26.2]  
minnoload = [3.27, 3.269, 3.268, 3.273, 3.271, 3.269, 3.286, 3.273, 26.2]  
minvoltages = [3.27, 3.269, 3.268, 3.273, 3.271, 3.269, 3.286, 3.273, 26.2]  
deltav = [0.018, 0.018, 0.018]  
amps = [8.4, 8.4]  
ah = [100.66, 100.66, 100.66, 0]  

[hour]  
timestamp = '20141008182806 '  
maxvoltages = [3.295, 3.291, 3.291, 3.296, 3.295, 3.293, 3.31, 3.296, 26.39]  
minnoload = [3.27, 3.269, 3.268, 3.273, 3.271, 3.269, 3.286, 3.273, 26.2]  
minvoltages = [3.229, 3.225, 3.222, 3.224, 3.216, 3.226, 3.231, 3.224, 25.83]  
deltav = [0.013, 0.02, 0.035]  
amps = [6.5, 95.3]  
ah = [86.73, 92.88, 100.66, 28]  

[currentday]  
timestamp = '20141008182806 '  
maxvoltages = [3.458, 3.481, 3.462, 3.492, 3.462, 3.463, 3.508, 3.506, 27.86]  
minnoload = [3.255, 3.254, 3.25, 3.255, 3.255, 3.257, 3.286, 3.25, 26.09]  
minvoltages = [3.214, 3.212, 3.202, 3.212, 3.2, 3.215, 3.231, 3.211, 25.73]  
deltav = [0.008, 0.052, 0.052]  
amps = [-35.0, 106.1]  
ah = [-4.17, 59.18, 100.66, 1108]  

[prevday]  
timestamp = '20141008000009 '  
maxvoltages = [3.373, 3.376, 3.375, 3.38, 3.38, 3.376, 3.393, 3.379, 27.05]  
minnoload = [3.26, 3.258, 3.261, 3.257, 3.263, 3.257, 3.267, 3.26, 26.11]  
minvoltages = [3.175, 3.161, 3.168, 3.16, 3.151, 3.181, 3.163, 3.175, 25.36]  
deltav = [0.004, 0.056, 0.056]  
amps = [-29.8, 111.7]  
ah = [61.0, 109.61, 163.9, 1440]  
[monthtodate]  
timestamp = '20141008182806 '  
maxvoltages = [3.467, 3.486, 3.465, 3.505, 3.464, 3.463, 3.508, 3.506, 27.86]  
minnoload = [3.254, 3.254, 3.25, 3.255, 3.255, 3.196, 3.261, 3.25, 26.07]  
minvoltages = [3.161, 3.157, 3.151, 3.158, 3.13, 3.177, 3.129, 3.161, 25.27]  
deltav = [0.004, 0.262, 0.262]  
amps = [-35.9, 189.9]  
ah = [-7.15, 86.37, 188.39, 11188]  

[yeartodate]  
timestamp = '20141008182806 '  
maxvoltages = [3.467, 3.486, 3.465, 3.505, 3.464, 3.463, 3.508, 3.506, 27.86]  
minnoload = [3.254, 3.254, 3.25, 3.255, 3.255, 3.196, 3.261, 3.25, 26.07]  
minvoltages = [3.161, 3.157, 3.151, 3.158, 3.13, 3.177, 3.129, 3.161, 25.27]  
deltav = [0.004, 0.262, 0.262]  
amps = [-35.9, 189.9]  
ah = [-7.15, 86.37, 188.39, 11188]  

[alltime]  
timestamp = '20141008182806 '  
maxvoltages = [3.467, 3.486, 3.465, 3.505, 3.464, 3.463, 3.508, 3.506, 27.86]  
minnoload = [3.254, 3.254, 3.25, 3.255, 3.255, 3.196, 3.261, 3.25, 26.07]  
minvoltages = [3.144, 3.15, 3.13, 3.14, 3.12, 3.139, 3.129, 3.13, 25.13]  
deltav = [0.004, 0.262, 0.262]  
amps = [-35.9, 192.3]  
ah = [-7.15, 95.64, 188.39, 14199]  

****maxvoltages**** is the maximum voltage measured over the time period of each cell and the pack as a whole 
****minnoload**** is the minimum voltage measured over the time period of each cell and the pack as a whole with a load of less than 10A  
****minvoltages**** is the minimum voltage measured over the time period for each cell and the pack as a whole  
****deltav**** is the difference in voltage between the highest and lowest cell in mV measured over the time period, the first reading is the lowest difference, the second in the maximum difference with a load less than 10A, the third is the maximum difference  
****amps**** is the maximum charge and maximum discharge current measured over the time period, negative is charge  
****ah**** is the DOD of the battery in Ah measured over the time period, my pack has a nominal rating of 360Ah, the first figure is the lowest DOD, with 0 being 'full', the second figure if the average DOD over the period, the third figure if the maximum DOD (360 should be empty), the forth figure is the number of samples the average is taken over, there is a minute between samples.  

I am now doing some hardware filtering so the large AC deltav voltages have dissapeared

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
