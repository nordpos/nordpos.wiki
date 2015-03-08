## For Linux

1) Create new database.
```
$ mysql -u user_name -p
```
```sql
CREATE DATABASE nordpos_db;
```
**or** (if you have exists database)

1) Create database back-up.
```
$ mysqldump -h localhost -u user_name -p nordpos_db > nordpos_db.sql
```
2) Create user and grant the access for NORD POS database.
```
$ mysql -uroot -p
```
```sql
CREATE USER 'nordposuser'@'localhost' IDENTIFIED BY 'nordpospass';
GRANT ALL PRIVILEGES ON nordpos_db . * TO 'nordposuser'@'localhost';
FLUSH PRIVILEGES;
```
3) Run application for configuration.
```
$ ./configure.sh
```
4) Setup database connection:
* select database type ```MySQL```;
* change path for driver library(by-default JDBC libraries placed in ```lib-jdbc``` folder of application);
* set connection URL to your database ```jdbc:mysql://localhost:3306/nordpos_db?useUnicode=true&characterEncoding=UTF-8&characterSetResults=UTF-8```;
* enter user name ```nordposuser``` and password ```nordpospass```.

![MySQL Configuration](https://cloud.githubusercontent.com/assets/1005780/5457539/90a466c4-8575-11e4-8dca-c98ddf59e8ad.png)

5) Disable start-up of Apache Derby Network Server.

![Database Server Start-up disable](https://cloud.githubusercontent.com/assets/1005780/5457537/90572f44-8575-11e4-8134-fdd0cdb5d9f0.png)

6) Save configuration changes and start NORD POS.
```
$ ./start.sh
```
7) Allow create new database.

![Default Database Create](https://cloud.githubusercontent.com/assets/1005780/5457653/696e7c60-8576-11e4-8abe-051d47ec20b4.png)

**or**

7) Allow database upgrade.

![Database upgrade](https://cloud.githubusercontent.com/assets/1005780/5430922/4ca2feac-8446-11e4-8e64-b7ccd2c58844.png)

8) After run initiation scripts, the application deploy(or upgrade) NORD POS database into your MySQL Server and run login panel.

**Finish**

![Login panel](https://cloud.githubusercontent.com/assets/1005780/5457774/521a996c-8577-11e4-994d-2481e7d353da.png)

