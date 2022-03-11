# Influxdb2.x install  
'''bash
$ wget https://dl.influxdata.com/influxdb/releases/influxdb2-2.1.1-linux-arm64.tar.gz  
$ tar xvfz influxdb2-2.1.1-linux-arm64.tar.gz  
$ cd influxdb2-2.1.1-linux-arm64  
$ sudo cp influxd /opt/uecs2influxdb  
$ sudo cp influxdb.service /etc/systemd/system  
'''  

## 自動起動 設定  
'''bash  
$ sudo systemctl start influxdb.service  
$ sudo systemctl enable influxdb.service  
'''

