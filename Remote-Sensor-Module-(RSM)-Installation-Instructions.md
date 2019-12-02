Remote Sensor Module (RSM) Install Instructions

This script is designed to run on a raspberry pi running raspbian. You can download the OS here: https://www.raspberrypi.org/downloads/raspbian/

The build with "recommended software" will have some dependencies already installed and will reduce your initial configuration time.

RSM dependencies, and how to install them:
sudo apt update (updates package listing)
sudo apt-get install openssh-server (optional but recommended)
sudo apt install python2.7 python-pip (install python 2.7 and pip for it)
sudo apt-get build-dep python-mysqldb (builds prerequisites for MySQL-python)
sudo pip install MySQL-python (installs MySQL-python)
sudo pip install Adafruit_DHT (Installs adafruit's code for the DHT sensor)
sudo pip install numpy (installs numpy for mathematical functions)

At this point you have all dependencies installed. You can connect the DHT. Is coded for the following pinout:
![Pin Out Diagram](![rsm_pinout](https://user-images.githubusercontent.com/56095993/69990850-7d10be80-1514-11ea-997a-37ca111b1f13.png))


With all the dependencies installed, you can no execute ./RSM.py

USAGE:

RSM.py <hostname> <SQL_server_ip>

both command line argument are optional. The program will take the first argument and use it as the hostname for this RSM. If none supplied it will default to the MAC address. The second argument will be used as the target SQL server to open. If not supplied the program will default to localhost.

