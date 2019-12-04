The Distributed Remote Environmental Sensor System (DRESS) system consists of three components which may run on different computers:
1. Remote Sensor Modules (aka RSM; there many be many of these)
2. A MariaDB database
3. A GUI

The MariaDB can be run on the same computer as an RSM, on the GUI machine, or on its own machine. It must be configured as described in [MySQL-Database-Creation-Instructions](https://github.com/kevinlrak/csu-eec521/wiki/MySQL-Database-Creation-Instructions).

The RSMs run via a Python script [RSM.py](https://github.com/kevinlrak/csu-eec521/blob/master/RSM/RSM.py) on Raspberry Pi computers. They use DHT11 sensors which can be cheaply acquired. The script requires some dependencies on the Pi as well as specific wiring configuration as described in [RSM Installation Instructions](https://github.com/kevinlrak/csu-eec521/wiki/Remote-Sensor-Module-(RSM)-Installation-Instructions).

The GUI is a C++ application which uses a CivetWeb backend and CanvasJS charts to display the sensor data. This can be compiled by following the instructions in [GUI Build Instructions](https://github.com/kevinlrak/csu-eec521/wiki/GUI-Build-Instructions).

Once the GUI is running, go to the URL noted in the standard output of the application. (Note that there is [a known issue](https://github.com/kevinlrak/csu-eec521/wiki/Known-Issues) which requires the use of Google Chrome.)