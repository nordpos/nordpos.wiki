## Upgrade Apache Derby DB For Linux
1) First step, you need download binary package.
```
$ wget http://sourceforge.net/projects/nordpos/files/app-platform/nordpos-3.0.0CE-linux-binary.tar.gz
```
2) Extract the contents of the package to home folder.
```
$ tar -xvzf nordpos-3.0.0CE-linux-binary.tar.gz
```
3) Create the database folder for [Apache Derby Network Server](http://db.apache.org/derby/papers/DerbyTut/ns_intro.html). 
```
$ mkdir ~/.derby-db
```
4) Copy  Openbravo POS 2.30.2 database to the database folder.
```
$ cp -avr ~/openbravopos-database ~/.derby-db
```
5) Run configuration of NORD POS.
```
$ cd ./nordpos-3.0.0CE
$ ./configure.sh
```
6) Set database link `jdbc:derby://localhost:1527/openbravopos-database`, user name `APP` and password `app`. 

![Database Config](https://cloud.githubusercontent.com/assets/1005780/5457538/909554ea-8575-11e4-825e-fbf7167e5191.png)

7) Save configuration change and start NORD POS.
```
$ ./start.sh
```
8) Allow database upgrade.

![Database upgrade](https://cloud.githubusercontent.com/assets/1005780/5430922/4ca2feac-8446-11e4-8e64-b7ccd2c58844.png)

9) After complete upgrade script, you will be get a new NORD POS with your Openbravo POS database.

**Before**

![Openbravo POS 2.30.2](https://cloud.githubusercontent.com/assets/1005780/5431051/3dceeaf0-8449-11e4-90ab-d41392251ff8.png)

**After**

![NORD POS 3.0.0CE](https://cloud.githubusercontent.com/assets/1005780/5431050/3d1ed426-8449-11e4-833e-2810f60321b5.png)