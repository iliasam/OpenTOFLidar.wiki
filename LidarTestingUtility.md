This utility is used for testing LIDAR in non-scanning mode. It could be used for changing all parameters of the LIDAR.  
Also it is used for testing work of the LIDAR.  
It looks so:  
![](https://github.com/iliasam/OpenTOFLidar/blob/develop/PC_Utility/testing_utility_screen.png)  
  
All communication with LIDAR are made by serial port.  
Button "Start" is used for sending "batch" measurements request (100 measurements).
Left table is used for displaying raw measurements results from the TDC. "START" column is delay between laser pulse and received signal, "WIDTH" is pulse width. "CORR. START" is calculated by utility from "START" and "WIDTH" data by calibration formula.