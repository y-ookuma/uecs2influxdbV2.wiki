### 1.python仮想環境作成
/home/pi/myenvに仮想環境作成と仮定

### 1-1.ライブラリインストール  
```
$ sudo apt-get -y update  
$ sudo apt-get -y upgrade  
$ sudo apt-get install git -y 
$ python3 -m venv myenv
$ source myenv/bin/activate
$ pip install -y python3-pandas
$ pip install -y docutils,python-geohash,pyephem,schedule,expect,xmltodict
$ pip install -y python3-influxdb
```
### 2.uecs2influxdb設定
``` 
$ wget https://github.com/y-ookuma/uecs2influxdbV2/archive/refs/heads/main.zip
$ unzip main.zip
$ cd uecs2influxdbV2-main
$ sudo cp -R * /
$ sudo chown pi:pi -R /opt/uecs2influxdbV2
$ sudo chmod +x -R /opt/uecs2influxdbV2

$ cd /opt/uecs2influxdbV2
設定ファイルを作成(現在流れているccmを取得してファイルを作成します。)
$ python3 make_ccm_json.py
設定ファイルを修正 データ取得する(savemodeを修正)
$ sudo nano uecs2influxdb.cfg
自動起動設定
$ sudo systemctl start uecs2influxdb.service
$ sudo systemctl enable uecs2influxdb.service

```

