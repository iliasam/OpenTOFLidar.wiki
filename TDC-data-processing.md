Simple diagram showing TDC lines:  
![Drawing1](https://github.com/iliasam/OpenTOFLidar/assets/10147086/bb9e605b-25e4-4f16-acef-2a06e093279c)  
STOP2 is configured for detecting rise and fall edges, so TDC will fix two events at STOP2.  
TDC is calculating (STOP2[0]-STOP1) value inside it, ant is is "Time of Flight" value.  
TDC is need to be reconfigured for calculating (STOP2[1]-STOP2[0]) value, which is a width of received pulse.  
  
Simple diagram showing how TDC data is processed in lidar firmware.  
![](https://github.com/iliasam/OpenTOFLidar/blob/develop/Images/DataProcessing.png)  
See [source code](https://github.com/iliasam/OpenTOFLidar/blob/develop/Firmware/not_scanning_fw/dist_measurement.c) and 
[source code](https://github.com/iliasam/OpenTOFLidar/blob/develop/Firmware/scanning_fw/dist_measurement.c) for scanning mode.  
  
"START, BIN" is measured by TDC (time-of-flight value).  
"WIDTH, BIN" is measured by TDC. 
  
"Reference zero distance, BIN" is calculated during scanning using measured distance to a "reference plate" and given real distance to the "reference plate".  
"Amplitude changing compensation" is used to compensate time "[Walk error](https://github.com/iliasam/OpenTOFLidar/wiki/Walk-error-calibration)".  
  
"BIN length constant" value is stored in Flash, this value must be measured and programmed to the MCU during [BIN length calibration](https://github.com/iliasam/OpenTOFLidar/wiki/TDC-BIN-length-calculation).  
See "BIN Length" value in "LidarTestingUtility".  
Default value ("DEFAULT_DIST_BIN_LENGTH" constant in "config.h") is near 14.5 mm/BIN.  
This value is calculated like (90ps * 3e8m/s / 2) = 13.5 mm/BIN, where 90ps is resolution of TDC-GP21.  