This calibration in needed to compensate walk error - error in time measurement, that appears because of changing amplitude of received signal.  
![](https://img-fotki.yandex.ru/get/198361/14557097.6/0_10da03_2cd9184c_orig.bmp)  
To compensate this error, MCU can calculate a special correction, based on measured pulse width (pulse width is correlated with pulse amplitude).  
See this description: https://github.com/iliasam/OpenTOFLidar/wiki/TDC-data-processing  

## Collecting calibration data
Firstly you will need to collect data to process.  
Data must be collected with stopped mirror.  
Calibration is correct only for LIDAR parameters that was set during calibration (laser voltage, APD voltage, comparator threshold voltage).  
All measurement must be done at the same distance, 1.5m for example.
* You need to run "LidarTestingUtility", open connection, confirm that distance is measured stabile.  
* Set "Auto Request Batch" switch.  
* Confirm that received signal is really high (see histogram width and "AVR WIDTH" value).  
* Press "START" button in "Slow Recording" panel.
* Begin to close **slowly** the receiving lens with something opaque. Confirm that light from laser can't reflect from that opaque object, and this object is not closing laser beam.
* Confirm that you do not touch LIDAR, so distance must be stable during measurements.
* Press "STOP" button in "Slow Recording" panel when received signal will be low (when histogram will be too wide and unstable).
You need to collect at least 20-30 points with different amplitude using this method.



