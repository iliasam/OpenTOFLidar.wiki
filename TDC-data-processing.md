Simple diagram showing how TDC data is processed in lidar firmware.  
![](https://github.com/iliasam/OpenTOFLidar/blob/develop/Images/DataProcessing.png)  
See [source code](https://github.com/iliasam/OpenTOFLidar/blob/develop/Firmware/not_scanning_fw/dist_measurement.c) and 
[source code](https://github.com/iliasam/OpenTOFLidar/blob/develop/Firmware/scanning_fw/dist_measurement.c) for scanning mode.  
  
"Reference zero distance, BIN" is calculated during scanning using measurement distance to a "reference plate".  
Amplitude changing compensation is used to compensate time "[Walk error](https://github.com/iliasam/OpenTOFLidar/wiki/Walk-error-calibration)".  
  
"BIN length" value is stored in Flash, this value must be measured and programmed to the MCU during [BIN length calibration](https://github.com/iliasam/OpenTOFLidar/wiki/TDC-BIN-length-calculation).  
See "BIN Length" value in "LidarTestingUtility".  
Default value ("DEFAULT_DIST_BIN_LENGTH" constant in "config.h") is near 14.5 mm/BIN.  
This value is calculated like (90ps * 3e8m/s / 2) = 13.5 mm/BIN, where 90ps is resolution of TDC-GP21.  