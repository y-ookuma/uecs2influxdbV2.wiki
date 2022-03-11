# Influxdb2.x install  

[https://portal.influxdata.com/downloads/](https://portal.influxdata.com/downloads/)

```bash
$ wget https://dl.influxdata.com/influxdb/releases/influxdb2-2.1.1-linux-arm64.tar.gz  
$ tar xvfz influxdb2-2.1.1-linux-arm64.tar.gz  
$ cd influxdb2-2.1.1-linux-arm64  
$ sudo cp influxd /opt/uecs2influxdb  
$ sudo cp influxdb.service /etc/systemd/system  
```

## 自動起動 設定  
```bash  
$ sudo systemctl start influxdb.service  
$ sudo systemctl enable influxdb.service  
```

# Telegraf install  
```bash
$ cd  
$ wget https://dl.influxdata.com/telegraf/releases/telegraf-1.21.4_linux_amd64.tar.gz
$ tar xf telegraf-1.21.4_linux_amd64.tar.gz
$ cd telegraf-1.21.4_linux_amd64
$ sudo cp * /
```