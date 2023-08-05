I use MariaDB and configured network access in the Add-on, Configuration so that I can access state information and statistics in the Home Assistant database via MySQL Workbench:
<p>
<img src="https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/0b4d2a8f-6fdd-4350-860d-b3de0dd065bf.pg" width="800">
<p>
You need to allow database access via port 3306 to allow My SQL Workbench to connect. Once you have configured the connection and connected, you will see the following tables in the database:
<p>
<img src="https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/dc170300-3899-4bd6-a26d-0087b103cb70.pg" width="800">
<p>
The main tables of interest for long term statistics are:

+ **statistics_meta:** meta data that gives sensor names, what data is collected and provides the metadata_id
+ **statistics:** contains the statistics data, organised in hourly summaries of the sensor data. Provides mean, min and max values for sensors with state_class 'measurement' and provides the state and sum values for sensors with the state_class 'total' or 'total_increasing'.

## Example Query

This query produces pv generation, feed in and load energy by day:

```
SELECT DATE(from_unixtime(start_ts)) AS date 
		, MAX(CASE WHEN statistic_id = 'sensor.pv_energy_today' THEN state ELSE NULL END) AS pv_energy_today
		, MAX(CASE WHEN statistic_id = 'sensor.feed_in_energy_today' THEN state ELSE NULL END) AS feed_in_energy_today
		, MAX(CASE WHEN statistic_id = 'sensor.load_energy_today' THEN state ELSE NULL END) AS load_energy_today
	FROM statistics s JOIN statistics_meta m on m.id=s.metadata_id
	WHERE statistic_id IN ('sensor.pv_energy_today', 'sensor.feed_in_energy_today', 'sensor.load_energy_today')
		AND from_unixtime(start_ts) > '2023-07-01'
    GROUP BY DATE(from_unixtime(start_ts))
	ORDER BY date;
 
```
