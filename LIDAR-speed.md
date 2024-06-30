I tested my Lidar at 15 RPS (Hz) mirror speed.  
That is corresponding to (15 Hz * (720 points/rotation)) = 10800 distance measurements per second (10.8kSPS).
  
At bigger scanning speed mirror vibration is higher, so I don't use it.  
What is the limiting factor for a scanning speed?  
TDC, especially communicating with it.  
I made a tests with "not_scanning_fw" - [dist_measurement_do_batch_meas()](https://github.com/iliasam/OpenTOFLidar/blob/c34166239b347931afe25a37b2f5463565a85bda/Firmware/not_scanning_fw/dist_measurement.c#L99C6-L99C36).  

