This utility is used for testing LIDAR in non-scanning mode. It could be used for changing all parameters of the LIDAR.  
Also it is used for testing work of the LIDAR.  
It looks so:  
![](https://github.com/iliasam/OpenTOFLidar/blob/develop/PC_Utility/testing_utility_screen.png)  
  
All communication with LIDAR are made by serial port.  
Button "Start" is used for sending "batch" measurements request (100 measurements).  
"Auto Request Batch" checkbox is used for sending "batch" requests periodically (twice per second).  

Left table is used for displaying raw measurements results from the TDC. "START" column is delay between laser pulse and received signal, "WIDTH" is pulse width. "CORR. START" is calculated by utility from "START" and "WIDTH" data by calibration formula. All values in TDC BINs.  

A field at the center of the utility is used for displaying data analyse results.  
"AVR TOF" - average value of "START" column.  
"TOF std. dev" - standard deviation calculated from "START" column data.  
"Max diff": maximum "START" values scattering.  
  
"Corr AVR TOF"- average value of "CORR. START" column.  
  
"AVR WIDTH" - average value of "WIDTH" column.  
"WIDTH std. dev" - standard deviation calculated from "WIDTH" column data.  

The is a histogram  under the results text field. It shows "START" column values scattering. Horizontal axis is in BINs, vertical - number of measurements.  
  
Right panel is used for controlling and setting parameters of the LIDAR.  
"Autore"