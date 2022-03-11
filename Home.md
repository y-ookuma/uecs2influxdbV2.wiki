### ライブラリインストール  
```
$ sudo apt-get -y update  
$ sudo apt-get -y install git python3-pip python3-pandas python3-influxdb  
$ sudo pip3 install xmltodict  
$ sudo pip3 install influxdb-client
```
### uecs2influxdbを/optにデプロイ
```
$ sudo git clone https://github.com/y-ookuma/uecs2influxdbV2.git
$ sudo mv uecs2influxdbV2 /opt/uecs2influxdb
$ cd /opt
$ sudo chown pi:pi -R /opt/uecs2influxdb
$ sudo chmod +x -R /opt/uecs2influxdb
```
