### influxdb的安装
>brew update 
 
>brew install influxdb

>ln -sfv /usr/local/opt/influxdb/*.plist ~/Library/LaunchAgents

>启动服务：
>brew services start/stop influxdb

### grafana的安装

>brew update

>brew reinstall grafana

>如果想从git安装最新版的grafana

    >>brew install --HEAD grafana/grafana/grafana
>brew tap homebrew/services
>brew services start/stop grafana
