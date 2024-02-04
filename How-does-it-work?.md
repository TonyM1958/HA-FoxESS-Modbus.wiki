Here's a rough schematic diagram of the arrangement of components if you have a hybrid inverter:

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/9206819b-f407-4fcf-b90a-ed5dc252a645)

This shows:

+ The major components (Smart Meter, Generation Meter, Inverter, BMS / Batteries, Main Load (e.g. your consumer unit and attached loads)
+ Optional componets (EPS, EV Charger, second or separate solar inverter)
+ Within the major components, the arrangement of internal subsystems (AC to DC converters, DC to AC converters etc)
+ Approximate efficiency or power consumption of the subsystem
+ Where the main variables / sensors are situated. You can look at the data from these sensors in the Fox Cloud data

You can use the path and figures in this diagram to work out rough system efficiencies. For example, when charging the battery:

+ Power is taken via the AC connection into the inverter and converted to DC with an efficiency of around 97%. This sets the charge power sent via the BAT connection to the BMS.
+ The BMS consumes around 30w from this power and uses the remainder to charge the batteries.
+ The battery has an internal resisitance that causes it to generate heat when charging. This means around 96% of the charge power sent to the BMS actually gets stored in the batteries.

When discharging the battery:

+ Power is taken from the battery, but battery losses mean the charge available is around 96% of the charge removed.
+ The BMS draws around 30W from the remaining battery power and sends the remainder to the inverter via the BAT connection.
+ The inverter converts this power to AC via the Main DC-AC converter, with an efficiency of around 97%.
+ The inverter consumes 120W of the power generated and the remainder is available via the AC connection to power the main load or to export to the grid.

Click ![System Schematic](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/30f0be41-99f5-408d-b122-58ad57d5bb12) to download a high resolution image.