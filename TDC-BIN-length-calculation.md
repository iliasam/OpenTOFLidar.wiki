TDC BIN length can vary from IC to IC.  
In my firmware there is no automatic TDC BIN length calibration (TDC can do it), so user must set it manually.  
You can set and see TDC BIN length value in **LidarTestingUtility**, see "BIN Length" value.
For accurate measuring TDC BIN length you need to:
* Use LidarTestingUtility
* Do [Walk error calibration](https://github.com/iliasam/OpenTOFLidar/wiki/Walk-error-calibration) or load calibration data to the LidarTestingUtility
* Enable "Auto Request Batch" switch
* Ensure that "CORR. START" values are not "-1", which mean that calibration is applied
* Ensure that "Corr AVR TOF" values is stable.
* Do distance measurements at 2-3 different distances, write down **real** distance value and corresponding "Corr AVR TOF" value.
* You can just calculate difference in distances and measured BINs values, and divide one diff. to another one:  
 (2567mm-1406mm)/(211,4BIN-131,6BIN)=14.5mm/BIN
* From other side, you can load your measurements to some math software, like SciDAVis, plot graph, do linear fit and see line slope coefficient:
![image](https://github.com/iliasam/OpenTOFLidar/assets/10147086/ad301b49-1036-45f2-9bb7-d766a56f23d1)
