This project requires a database to store collected temperature and humidity data.

To install and configure on a *nix system, please follow directions below

from a terminal, execute the following commands to download and install the mysql server package

``` bash
sudo apt-get update
sudo apt-get install mysql-server
```

If you want the SQL server to respond to remote hosts, you must Edit /etc/mysql/my.cnf - add the following three lines at the end:

``` xml
[mysqld]
skip-networking=0
skip-bind-address
```

now you must create the user, database, and table for storing data.

``` sql
sudo mysql
CREATE USER 'monitor'@'%' IDENTIFIED BY 'monitor';
CREATE DATABASE DRESS_ATMOSPHERIC;
GRANT ALL PRIVILEGES ON DRESS_ATMOSPHERIC.* TO 'monitor'@'%';
use DRESS_ATMOSPHERIC;
CREATE TABLE DHT11(datetime TIMESTAMP NOT NULL DEFAULT NOW(), sensor_number TEXT, temperature NUMERIC, humidity NUMERIC);
```

your SQL server is now set up and ready to store data from various RSMs!