This is a schematic diagram of the arrangement of components if you have a hybrid inverter:

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/bfaae3e2-c704-4476-9935-ef5888d5af61)

Click [here](https://github.com/TonyM1958/HA-FoxESS-Modbus/files/14158492/System.schematic.pdf) to download a PDF file containing a high resolution image.

This shows:

+ The major components (Smart Meter, Generation Meter, Inverter, Main Load (e.g. your consumer unit and attached loads)
+ High Voltage batteries such as HV/Mira, ECS or EP. EP can have up to 4 parallel connected batteries.
+ Primary solar panels, connected directly to the hybrid inverter. These are not present for a battery only (AC) inverter.
+ Secondary generation sources, such as separate solar inverters, previous FIT installlations, solar panels with micro-inverters or a wind turbine with a grid tied inverter. Often, these will have their own generation meters (not shown)
+ Optional components, such EPS for backup power and/or an EV Charger, connected so it does not discharge the battery. The diagram shows EPS using the internal change-over switch. More information on EPS is available [here](https://github.com/TonyM1958/HA-FoxESS-Modbus/wiki/Emergency-Power-Supply)
+ Within the major components, the arrangement of internal subsystems (AC to DC converters, DC to AC converters etc)
+ Approximate efficiency or power consumption of the subsystem. The figures given are based on H1-6.0-E and HV BMS v2 and may differ slightly for other inverter or batteries.
+ Where the main sensor parameters are collected from. You can look at the data from these in the [Fox ESS Cloud](https://github.com/TonyM1958/HA-FoxESS-Modbus/wiki/Fox-ESS-Cloud). This data is used to populate the Fox apps and Energy Stats.

The diagram is for a single phase system, showing the L connections in brown. The topology of a three phase system is very similar with R, S and T connections instead of the single live phase. Neutral and Earth connections are not shown.

You can follow power as it flows down a path, based on work mode and use the efficiency figures in this diagram to work out approximate system efficiencies and understand where losses are incurred.

For example, when charging the battery:

+ Grid power is drawn via the AC connection into the inverter and converted to DC with an efficiency of around 97%. This sets the DC charge power that is sent via the BAT connection to the BMS.
+ The BMS consumes around 30w from this power and uses the remainder to charge the batteries.
+ The battery has an internal resisitance (this results in heat generation when charging). Around 96% of the charge sent to the BMS gets stored as energy in the batteries after losses.

When discharging the battery:

+ DC power is taken from the battery. Battery losses mean the power available is around 96% of the stored energy that is removed.
+ The BMS takes 30W from the battery power and sends the remainder to the inverter via the BAT connection.
+ The inverter converts this DC power to AC via the Main DC-AC converter, with an efficiency of around 97%.
+ The inverter consumes 120W of the power generated.
+ The remainder is provided via the AC connection to power your main load and/or to export to the grid via your Smart Meter.


## Battery Losses

Batery losses are modelled using an ideal battery with an internal resistance that results in power loss both when charging and discharging the battery. Typically, the internal resistance of a battery is around 0.072 ohms (basd on HV2600). So, if you have 2 batteries in series, the total resistance is 0.144 ohms. 6 batteries is 0.432 ohms etc.

Battery losses depend on the charge / discharge current being used. The power lost is I squared R (current squared x internal resistance). Here are 2 examples of working out the charging losses:

4 x batteries, being charged at 6kW:
+ The battery charge power is 5.820kW after AC-DC conversion.
+ The BMS consumes 30W, leaving 5.790kW for battery charging.
+ With 4 x 54v, the nominal battery voltage is 216v, so the charge current is (5790W / 216V) = 26.8A.
+ The internal resistance is 4 x 0.07 = 0.288 ohms.
+ The power lost when charing is (26.8A x 26.8A x 0.288) = 207W.
+ The charge being added to the battery is (5790 - 207) = 5.583kW.
+ The battery loss is 207/5790 = 3.6%.
+ The battery efficiency is 96.4%.
+ The overall losses are (6000 - 5583) = 417W and the overall charging efficiency is (5583 / 6000) = 93.1%.
+ Adding 10kWh takes (10000Wh / 5583W x 60) = 108 minutes.
+ The overall losses are (417W x 108 / 60) = 0.751kWh

If the same 4 batteries are charged with the maximum charge current set to 16A:
+ The charge power is 216V x 16A = 3.456kW.
+ The BMS consumes 30W, leaving 3.426kW.
+ The power lost charging the battery is (16A x 16A x 0.288) = 74W.
+ The charge being added to the battery is (3426 - 74) = 3.352kW.
+ The battery loss is 74W/3426W = 2.15%.
+ The battery efficiency is 97.8%.
+ The input power is (3456W / 0.97) = 3.563kW.
+ The overall losses are (3563 - 3352) = 211W and the overall charging efficiency is (3352 / 3563) = 94.1%.
+ Adding 10kWh takes (10000Wh / 3352W x 60) = 179 minutes.
+ The overall losses are (211W x 179 / 60) = 0.629kWh

Battery efficiency and absolute losses are marginally improved by reducing the charge current, but not by a really significant amount.

 


