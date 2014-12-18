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
4) Remove 
```
$ rm -rf nordpos-translation-ru-master
```
5) Start configuration and select 