The DRESS project requires some external dependencies. However, the acquisition of these dependencies has been integrated into the project files. Provided you already have common build tools (gcc, make, CMake, etc) installed, you can just run the following commands. These mirror the instructions given to Travis CI in .travis.yml

> curl -sS https://downloads.mariadb.com/MariaDB/mariadb_repo_setup | sudo bash

> sudo apt-get update

> sudo apt-get remove --purge mysql-server mysql-client libmysqlclient-dev

> sudo apt-get -y install mariadb-server libmariadb-dev libmariadbclient-dev libssl-dev

> mkdir build

> cd build

> cmake .. -DBUILD_CIVETWEB=ON -DBUILD_MARIADBCPP=ON

> cmake --build . --target all --parallel $[`nproc`+1]

> cmake ..

> cmake --build . --target all --parallel $[`nproc`+1]
