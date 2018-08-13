![alt-tag](https://github.com/UVAdMIST/stormwater-iot/blob/master/images/Influxdb_logo.png)

Influx DataBase is a time series database platform that allows the user to collect data and display it graphically. It was ideal for this project because we wanted to see the level of water in the pond as a function of time.

Because my laptop runs Windows 10, I needed special instruction on how to install the applications for InfluxDB. TICK stands for Telegraf, InfluxDB, Chronograf, Kapacitor.
https://www.influxdata.com/blog/running-the-tick-stack-on-windows\

Once everything is installed from this webpage, several command prompts must be open in order for the service to work. I decided to use [Node-Red](https://github.com/UVAdMIST/stormwater-iot/wiki/Node-red) rather than Telegraf for time series data collection from The Things Network.

cmd ---> cd C:\Program Files\InfluxDB ---> influxd.exe

cmd ---> cd C:\Program Files\InfluxDB ---> influx.exe

cmd as admin ---> cd C:\Program Files\Chronograf ---> chronograf.exe

