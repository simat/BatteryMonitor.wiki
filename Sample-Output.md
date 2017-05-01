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
timestamp = '20170501213100 '  
maxvoltages = [3.293, 3.291, 3.293, 3.292, 3.297, 3.292, 3.3, 3.298, 26.39]    
maxnocharge = [3.293, 3.291, 3.293, 3.292, 3.297, 3.292, 3.3, 3.298, 26.39]  
minnoload = [3.293, 3.291, 3.293, 3.292, 3.297, 3.292, 3.3, 3.298, 26.39]  
minvoltages = [3.293, 3.291, 3.293, 3.292, 3.297, 3.292, 3.3, 3.298, 26.39]  
deltav = [0.009, 0.009, 0.009]  
ioutmax = [3.4, 0.0, 3.4]  
kwoutmax = [0.09, 0.001, 0.089]  
kwhout = [0.001584, 1.6e-05, 0.001568]  
iinmax = [3.4, 0.0, 3.4]  
kwinmax = [-0.023, -0.0, -0.003]  
kwhin = [0.0, 0.0, 0.0]  
ah = [96.06, 96.06, 96.06, 0, 0.0, 0.06, 0.0]  
dod = [101.7, 101.7, 101.7, -96]  
power = [0.0, 0.001586, 1.6e-05, 0.00157]  

[hour]  
timestamp = '20170501213100 '  
maxvoltages = [3.298, 3.296, 3.298, 3.299, 3.303, 3.298, 3.309, 3.308, 26.43]  
maxnocharge = [3.298, 3.296, 3.298, 3.299, 3.303, 3.298, 3.309, 3.308, 26.43]  
minnoload = [3.291, 3.291, 3.291, 3.291, 3.296, 3.291, 3.294, 3.297, 26.38]  
minvoltages = [3.288, 3.286, 3.288, 3.288, 3.29, 3.289, 3.288, 3.288, 26.36]  
deltav = [0.008, 0.017, 0.018]  
ioutmax = [9.5, 0.0, 9.5]  
kwoutmax = [0.251, 0.001, 0.25]  
kwhout = [0.07826, 0.00063, 0.07772]  
iinmax = [3.3, 0.0, 3.3]  
kwinmax = [-0.023, -0.0, -0.003]  
kwhin = [0.0, 0.0, 0.0]  
ah = [93.15, 94.384516, 96.06, 31, 0.0, 3.01, 0.0]  
dod = [98.78, 100.022258, 101.7, -96]  
power = [0.0, 0.078257, 0.000552, 0.077705]  

[currentday]  
timestamp = '20170501213100 '  
maxvoltages = [3.397, 3.404, 3.396, 3.405, 3.402, 3.397, 3.401, 3.399, 27.23]  
maxnocharge = [3.375, 3.379, 3.371, 3.38, 3.372, 3.375, 3.377, 3.371, 27.04]  
minnoload = [3.273, 3.27, 3.27, 3.272, 3.271, 3.275, 3.27, 3.27, 26.23]  
minvoltages = [3.201, 3.197, 3.192, 3.2, 3.182, 3.208, 3.188, 3.193, 25.63]  
deltav = [0.001, 0.063, 0.053]  
ioutmax = [129.7, 0.1, 137.3]  
kwoutmax = [3.328, 0.002, 3.522]  
kwhout = [3.31974, 0.01901, 5.26185]  
iinmax = [-30.2, -32.5, -0.3]  
kwinmax = [-0.821, -0.883, -0.011]  
kwhin = [-2.84627, -4.80642, -0.00102]  
ah = [15.14, 70.01188, 104.8, 1291, -104.47, 125.91, -178.72]  
dod = [20.7, 75.508631, 110.27, -96]  
power = [-2.767627, 3.241096, -4.787518, 5.260987]  

[prevday]  
timestamp = '20170501000000 '  
maxvoltages = [3.382, 3.384, 3.382, 3.388, 3.389, 3.383, 3.389, 3.388, 27.12]  
maxnocharge = [3.367, 3.369, 3.364, 3.372, 3.366, 3.369, 3.368, 3.366, 26.98]  
minnoload = [3.279, 3.286, 3.286, 3.286, 3.288, 3.288, 3.289, 3.287, 26.34]  
minvoltages = [3.279, 3.278, 3.272, 3.279, 3.264, 3.285, 3.27, 3.275, 26.25]  
deltav = [0.001, 0.04, 0.025]  
ioutmax = [89.2, 0.1, 89.5]  
kwoutmax = [2.341, 0.002, 2.35]  
kwhout = [1.33007, 0.02454, 1.75633]  
iinmax = [-35.7, -36.1, 0.4]  
kwinmax = [-0.969, -0.98, -0.011]  
kwhin = [-1.70891, -2.15859, 0.0]  
ah = [40.19, 76.067497, 101.93, 1440, -63.44, 50.78, -80.46]  
dod = [45.43, 81.259351, 107.05, -97]  
power = [-1.704489, 1.325921, -2.134841, 1.756273]  

[monthtodate]  
timestamp = '20170501213100 '  
maxvoltages = [3.397, 3.404, 3.396, 3.405, 3.402, 3.397, 3.401, 3.399, 27.23]  
maxnocharge = [3.375, 3.379, 3.371, 3.38, 3.372, 3.375, 3.377, 3.371, 27.04]  
minnoload = [3.273, 3.27, 3.27, 3.272, 3.271, 3.275, 3.27, 3.27, 26.23]  
minvoltages = [3.201, 3.197, 3.192, 3.2, 3.182, 3.208, 3.188, 3.193, 25.63]  
deltav = [0.001, 0.063, 0.053]  
ioutmax = [129.7, 0.1, 137.3]  
kwoutmax = [3.328, 0.002, 3.522]  
kwhout = [3.31974, 0.01901, 5.26185]  
iinmax = [-30.2, -32.5, -0.3]  
kwinmax = [-0.821, -0.883, -0.011]  
kwhin = [-2.84627, -4.80642, -0.00102]  
ah = [15.14, 70.01188, 104.8, 1291, -104.47, 125.91, -178.72]  
dod = [20.7, 75.508631, 110.27, -96]  
power = [-2.767627, 3.241096, -4.787518, 5.260987]  

[yeartodate]  
timestamp = '20170501213100 '  
maxvoltages = [3.469, 3.518, 3.472, 3.52, 3.466, 3.466, 3.535, 3.541, 27.91]  
maxnocharge = [3.463, 3.505, 3.463, 3.507, 3.456, 3.46, 3.535, 3.541, 27.86]  
minnoload = [3.018, 2.937, 3.019, 3.032, 3.046, 3.068, 3.096, 3.056, 24.31]  
minvoltages = [2.928, 2.836, 2.922, 2.926, 2.939, 2.975, 2.994, 2.959, 23.51]  
deltav = [0.0, 0.184, 0.173]  
ioutmax = [245.7, 0.1, 235.1]  
kwoutmax = [5.835, 0.003, 5.977]  
kwhout = [330.15675, 0.40833, 477.79218]  
iinmax = [-45.4, -47.2, -0.8]  
kwinmax = [-1.134, -1.273, -0.021]  
kwhin = [-342.87779, -488.59339, -0.01657]  
ah = [-21.0, 104.184819, 329.53, 173229, -13057.46, 12995.41, -18547.38]  
dod = [-17.17, 105.591093, 330.81, 9]  
power = [-346.1307, 333.969679, -494.035792, 481.874771]  

[alltime]  
timestamp = '20170501213100 '  
maxvoltages = [3.687, 3.736, 3.693, 3.712, 9.881, 3.773, 3.796, 3.809, 29.56]  
maxnocharge = [3.469, 3.52, 3.476, 3.511, 3.47, 3.468, 3.535, 3.541, 27.91]  
minnoload = [3.018, 2.937, 3.019, 3.032, 3.046, 3.068, 3.096, 2.584, 19.69]  
minvoltages = [2.928, 2.836, 2.922, 2.926, 2.939, 2.975, 2.994, 2.584, 19.69]  
deltav = [0.0, 13.296, 13.296]  
ioutmax = [245.7, 0.1, 235.1]  
kwoutmax = [5.835, 0.003, 5.977]  
kwhout = [1344.65105, 0.40833, 1819.51565]  
iinmax = [-47.8, -47.7, -0.8]  
kwinmax = [-1.134, -1.273, -0.021]  
kwhin = [-1403.18721, -1898.63647, -0.01657]  
ah = [-34.68, 80.376047, 329.53, 1251144, -69261.4, 68873.57, -73024.25]  
dod = [-37.43, 82.14106, 330.81, 16]  
power = [-1406.440294, 1348.464027, -1904.078747, 1823.599096]  

**maxvoltages** is the maximum voltage measured over the time period of each cell and the pack as a whole   
**maxnocharge** is the maximum voltage measured over the time period of each cell and the pack as a whole which is being charged at less than 10A  
**minnoload** is the minimum voltage measured over the time period of each cell and the pack as a whole with a load of less than 10A  
**minvoltages** is the minimum voltage measured over the time period for each cell and the pack as a whole  
**deltav** is the difference in voltage between the highest and lowest cell in mV measured over the time period, the first reading is the lowest difference, the second in the maximum difference with a load less than 10A, the third is the maximum difference  
**ioutmax** are the maximum output current readings for each current shunt over the time period  
**kwoutmax** are the maximum power outputs trough each shunt over the time period  
**kwhout** are the energy outputs through each shunt over the time period  
**iinmax** are the maximum current input readings for each current shunt over the time period  
**kwinmax** are the maximum power inputs trough each shunt over the time period 
**kwhin** are the energy inputs through each shunt over the time period  
**ah** is the raw DOD of the battery in Ah measured over the time period, my pack has a nominal rating of 360Ah, the first figure is the lowest DOD, with 0 being 'full', the second figure if the average DOD over the period, the third figure if the maximum DOD (360 should be empty), the forth figure is the number of samples the average is taken over, the fifth figure is the total charge in Ah, the sixth figure is the total discharge in Ah, the seventh figure is the total charge going to the load. There is a minute between samples.  
**dod** is the DOD of the battery adjusted for battery efficiency losses. The first figure is the lowest DOD, with 0 being 'full', the second figure if the average DOD over the period, the third figure if the maximum DOD, the forth figure is the time since the battery was full in days  
**power** first figure is the power going into the battery over the period, the second figure is the power drawn from the battery over the period, the third figure is the power generated by external sources over the period, the last figure is the power going to the load over the period. 

### Sample Daily Summary statistics

('timestamp', "'20170430000001 '")  
('maxvoltages', '[3.354, 3.356, 3.352, 3.362, 3.358, 3.359, 3.362, 3.357, 26.89]')  
('maxnocharge', '[3.346, 3.348, 3.343, 3.352, 3.345, 3.35, 3.348, 3.345, 26.81]')  
('minnoload', '[3.228, 3.223, 3.228, 3.23, 3.231, 3.233, 3.233, 3.23, 25.87]')  
('minvoltages', '[3.151, 3.151, 3.143, 3.151, 3.14, 3.155, 3.156, 3.141, 25.23]')  
('deltav', '[0.001, 0.024, 0.024]')  
('ioutmax', '[130.8, 0.1, 131.8]')  
('kwoutmax', '[3.3, 0.002, 3.326]')  
('kwhout', '[1.49427, 0.02679, 2.4605]')  
('iinmax', '[-26.7, -30.6, -0.8]')  
('kwinmax', '[-0.713, -0.816, -0.021]')  
('kwhin', '[-3.86131, -4.83975, -0.01556]')  
('ah', '[73.61, 143.925462, 217.44, 1440, -144.41, 57.98, -181.14]')  
('dod', '[78.55, 148.795063, 222.27, -98]')  
('power', '[-3.858553, 1.491431, -4.812206, 2.445084]')  

('timestamp', "'20170501000000 '")  
('maxvoltages', '[3.382, 3.384, 3.382, 3.388, 3.389, 3.383, 3.389, 3.388, 27.12]')  
('maxnocharge', '[3.367, 3.369, 3.364, 3.372, 3.366, 3.369, 3.368, 3.366, 26.98]')  
('minnoload', '[3.279, 3.286, 3.286, 3.286, 3.288, 3.288, 3.289, 3.287, 26.34]')  
('minvoltages', '[3.279, 3.278, 3.272, 3.279, 3.264, 3.285, 3.27, 3.275, 26.25]')  
('deltav', '[0.001, 0.04, 0.025]')  
('ioutmax', '[89.2, 0.1, 89.5]')  
('kwoutmax', '[2.341, 0.002, 2.35]')  
('kwhout', '[1.33007, 0.02454, 1.75633]')  
('iinmax', '[-35.7, -36.1, 0.4]')  
('kwinmax', '[-0.969, -0.98, -0.011]')  
('kwhin', '[-1.70891, -2.15859, 0.0]')  
('ah', '[40.19, 76.067497, 101.93, 1440, -63.44, 50.78, -80.46]')  
('dod', '[45.43, 81.259351, 107.05, -97]')  
('power', '[-1.704489, 1.325921, -2.134841, 1.756273]')  

The format is the same as the summary data

The program also produces a monthly and yearly summary file
