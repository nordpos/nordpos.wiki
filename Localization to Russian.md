## Downloading and installing the language package 
1) Download the latest version of the language package from [Russian translation project](https://github.com/nordpos/nordpos-translation-ru).
```
$ cd ./nordpos-3.0.0CE
$ wget -O nordpos-translation-ru-master.zip https://github.com/nordpos/nordpos-translation-ru/archive/master.zip
```
2) Extract files from a package to the application folder.
```
$ unzip nordpos-translation-ru-master.zip
```
3) Copy the property files of translation to the application folder.
```
$ cp -rT ./nordpos-translation-ru-master ./
```
4) Remove source codes of localization.
```
$ rm -rf nordpos-translation-ru-master
```
5) Start configuration and select Russian locale.
```
$ ./configure.sh
```
![Russian Locale](https://cloud.githubusercontent.com/assets/1005780/5483485/d5e89bce-869c-11e4-8270-dae2d4b71db4.png)

6) Save configuration changes and start NORD POS.
```
$ ./start.sh
```

** Finish **

![Maintenance menu ru](https://cloud.githubusercontent.com/assets/1005780/5483486/d5e93d54-869c-11e4-830a-f501b65f35e5.png)

