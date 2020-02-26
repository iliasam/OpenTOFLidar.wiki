Resolution of this LIDAR depends on distance to the object, object surface type (color), and incidence angle value.  
  
I had tested distance measurement quality is scanning mode, using "LidarScanningTest" utility. This utility allows to calculate scattering of the measured distance values in given direction (only for one laser beam). Calculated results are looking so:
![](https://github.com/iliasam/OpenTOFLidar/blob/develop/Images/distance_histogram/A1_10m.png)  
This histogram is calculated by 20 last scans, captured from the LIDAR. Values at the horizontal axis are in centimeters, values at the vertical axis are number of scans.  
Distance to the object is 10.13m, standard deviation is ±1.1 cm, total distances scattering is 3cm. 

Here are another measurements:  
![](https://github.com/iliasam/OpenTOFLidar/blob/develop/Images/distance_histogram/A2_20m.png)  
  
![](https://github.com/iliasam/OpenTOFLidar/blob/develop/Images/distance_histogram/A3_25m.png)  
  
![](https://github.com/iliasam/OpenTOFLidar/blob/develop/Images/distance_histogram/A4_27m.png)  
  
![](https://github.com/iliasam/OpenTOFLidar/blob/develop/Images/distance_histogram/A6_30m.png)  

