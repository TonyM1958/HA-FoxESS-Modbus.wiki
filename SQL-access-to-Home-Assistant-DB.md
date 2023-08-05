You can access state information and statistics from the Home Assistant database via SQL if you wish.

I use MySQL Workbench for this:

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/0b4d2a8f-6fdd-4350-860d-b3de0dd065bf)

You need to allow database access via port 3306 to allow My SQL Workbench to connect. I use MariaDB and configured network access in the Add-on, Configuration.

Once you have configured the connection and connected, you will see the following tables in the database:

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/dc170300-3899-4bd6-a26d-0087b103cb70)

The main tables of interest for long term statistics are:

+ **statistics_meta:** meta data that gives sensor names, what data is collected and provides the metadata_id
+ **statistics:** contains the statistics data, organised in hourly summaries of the sensor data. Provides mean, min and max values for sensors with state_class 'measurement' and provides the state and sum values for sensors with the state_class 'total' or 'total_increasing'.

## Example Query

This query produces pv generation, feed in and load energy by day:

```
select DATE(from_unixtime(start_ts)) as date 
		, MAX(CASE WHEN statistic_id = 'sensor.pv_energy_today' THEN state ELSE NULL END) as pv_energy_today
		, MAX(CASE WHEN statistic_id = 'sensor.feed_in_energy_today' THEN state ELSE NULL END) as feed_in_energy_today
		, MAX(CASE WHEN statistic_id = 'sensor.load_energy_today' THEN state ELSE NULL END) as load_energy_today
	from statistics s inner join statistics_meta m on m.id=s.metadata_id
	where statistic_id in ('sensor.pv_energy_today', 'sensor.feed_in_energy_today', 'sensor.load_energy_today')
		and from_unixtime(start_ts) > '2023-07-01'
    group by DATE(from_unixtime(start_ts))
	order by date;
```
