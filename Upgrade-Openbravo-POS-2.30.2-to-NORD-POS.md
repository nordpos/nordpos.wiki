## For Linux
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
6) Start NORD POS.
```
$ ./start.sh
```
