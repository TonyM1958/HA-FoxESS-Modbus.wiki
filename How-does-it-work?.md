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
+ Approximate efficiency or power consumption of the subsystems. The figures given are based on H1-6.0-E and HV BMS v2 and may differ slightly for other inverter or batteries. In practice, inverter operating power is drawn from multiple sources and varies with operating mode and PV generation. The value shown is when no PV generation is available.
+ Where the main sensor parameters are collected from. You can look at the data from these in the [Fox ESS Cloud](https://github.com/TonyM1958/HA-FoxESS-Modbus/wiki/Fox-ESS-Cloud). This data is used to populate the Fox apps and Energy Stats.

The diagram is for a single phase system, showing the L connections in brown. The topology of a three phase system is very similar with R, S and T connections instead of the single live phase. Neutral and Earth connections are not shown.

You can follow power as it flows down a path, based on work mode and use the efficiency figures in this diagram to work out approximate system efficiencies and understand where losses are incurred.

For example, when charging the battery:

+ Grid power is drawn via the AC connection into the inverter and converted to DC with an efficiency of around 97%. This sets the DC charge power that is available via the BAT connection to the BMS.
+ The BMS consumes around 30w from this power and uses the remainder to charge the batteries.
+ The battery has an internal resisitance (this results in heat generation when charging). Around 96% of the energy sent to the BMS gets stored as residual energy in the batteries.

When discharging the battery:

+ DC power is taken from the battery. Battery discharge losses also heat the battery and the energy available is around 96% of the residual energy that is removed.
+ The BMS takes 30W from the battery power and makes the remainder available to the inverter via the BAT connection.
+ The inverter converts the DC power to AC via the Main DC-AC converter, with an efficiency of around 97%.
+ The inverter consumes 120W of the power generated (H1 or H1-G2, KH is up to 170W and H3 is up to 300W)
+ The remainder is provided via the AC connection and generation meter to power your main load and/or to export to the grid via your Smart Meter.

This is the model used to determine the system performance when using [charge_needed()](https://github.com/TonyM1958/FoxESS-Cloud#charge-needed)

## Grid Balance

A common question is "why am I drawing from the grid?" and a common answer is that the inverter needs this to 'sample' or 'sync' with the grid.

This is not correct. The inverter is able to work without drawing or sending any significant power to the grid. Technically, the inverter measures the grid voltage and frequency but operates as an AC current source.

The grid CT clamp is used to determine how much current (power) the inverter will output. When you are importing from the grid, the inverter increases it's output current to reduce the current flowing through the grid CT clamp to balance out your grid import. When you are exporting to the grid, the inverter pushes current into the grid. The inverter is constantly measuring the grid current and adjusting it's output current to offset changes in your loads.

The reason you see very small amounts of constant import and export is due to control loop hysteresis. Here's a simple hysteresis curve to illustrate how the system settles around the system 'null' point, where the grid CT (input) current = 0:
<br><br>
<img width="480" height="320" alt="simple hysteresis curve" src="https://github.com/user-attachments/assets/24ffca72-41d8-488f-b228-5e08a6e6e0ff" />
<br><br>
This a common (and desirable) characteristic of system control loops that helps system stability and noise immunity. It produces a small memory effect or 'deadband' around the 'null' point with some import and export leakage, often of the order of 10 to 20 watts. As loads switch on and off, the null point will move between import and export and the longer term average will be close to zero.

Meter compensation aims to offset the control loop hysterisis towards import (+ve) or export (-ve). This is installer settings that can be adjusted on request. Note that this setting does not affect the data shown by the app so you will need to confirm any changes by checking the grid power readings on your energy supplier smart meter.

## Control Loop Dynamics

With changes in load, you draw from the grid when a load switches on, until the inverter output increases to balance the new load. On the flip side, when a load switches off, the inverter exports to the grid until it reduces it's output power to bring the system back into balance. This effect is determined by the size of the step changes in your loads and how fast they switch on and off (larger loads = bigger steps, more frequent switching = more steps).

This diagram shows this happening, with an import spike when a load switches on and an export spike when it switches off. This is based on 10s sampling of data. In practice, its very difficult to capture these spikes as they are only 1 second in duration:
<br><br>
<img width="640" alt="image" src="https://github.com/user-attachments/assets/a29d97d1-1bf5-452c-babe-5b701fc599b9" />
<br><br>
The duration of the spikes look a lot longer in the app because they are being sampled and the value may be shown for up to 5 minutes (depending on the app refresh rate).

You may be able to influence the static import and export (due to hysteresis) by adjusting the Meter Compensation on the inverter (if you have this setting) but you will not be able to trim out the leakage caused by your load switching. In fact, changing the meter compensation may increase your export leakage and not reduce your import leakage.

## Three Phase Grid Balance
The way the inverter balances your consumption is different for 3 phase system compared to single phase. This is because, with 3 phase, you can import and export on different phases at the same time. A 3 phase inverter can operate in 2 diferent modes, where the inverter output is balanced or unbalanced. This affects how power flows across the 3 phases.
<br><br>
<img width="520" alt="three phase" src="https://github.com/user-attachments/assets/062ff667-45a6-4d56-ba11-9829b41feec9" />
<br><br>
Where the inverter output is balanced, it will produce balanced power equivalent to the total load to reduce the imported or exported power to 0W. For example, if you have a 12kW 3 phase inverter, each phase can output 4kW:

+ you have unbalanced loads, where L1 load = 6kW, L2 load = 2kW and l3 Load = 1kW
+ the total load is 9kW (less than the inverter). In this case, the inverter will balance the load by outputting 3kW per phase (3 x 3kW = 9kW)
+ L1 will import 3kW from the grid (6kW - 3kW), L2 will export 1kW to the grid (2kW - 3kW) and L3 will export 2kW to the grid (1kW - 3kW)
+ the net imported / exported grid power is 3kW - 1kW - 2kW = 0kW
+ the energy cost will be zero.

If the inverter output is unbalanced, each phase will produce a power to match the load. In this case, the max per phase output is 4kW:
+ L1 will import 2kW from the grid (6kW - 4kW)
+ L2 and L3 will import nothing from the grid (2kW - 2kW, 1kW - 1kW)
+ net imported / exported from the grid is 2kW + 0kW + 0kW)
+ the energy cost will be non-zero.

Operating the inverter is unbalanced output mode is intended for us in regions that do not operate net metering and will be charged for all import. The inverter should be operated in balanced output mode where net metering is available so you can run unbalanced loads up to the power rating of the inverter.

<i>The inverter uses unbalanced outputs in EPS mode to match the load on each phase as it cannot import or export from the grid. In the example above with a 12kW inverter, the load per phase is limited to 4kW. Exceeding 4kW on any phase will produce an overload fault.</i>

## What happens as the battery reaches capacity?
The BMS controls the maximum battery charge current and varies this according to the temperature and battery SoC. When the battery cell temperature falls below 21C, the charge current is progressively limited to 15A at 20C, 10A at 15C, 5A at 10C and 0A at 5C as explained [here](https://github.com/TonyM1958/HA-FoxESS-Modbus/wiki/Battery-Management#battery-temperature).

When charging, as long as the battery cell temperature is 21C or higher, the BMS will allow the max charge current (typically 50A) until the battery SoC reaches 70%. At this point, the charge current is progressively reduced from 25A at 70% down to 0A at 100%.

<i>If the battery is charging from solar and battery charging is being limited, you may see the inverter start to export excess generation.</i>
<br><br>
<img width="640" alt="image" src="https://github.com/user-attachments/assets/ab341a7e-104f-41f9-a9fd-d009670a3c1e" />
<br><br>

As the SoC rises over 90%, the battery voltage starts to rise quickly becasue the cells are full and can no longer accept as much charge. The BMS reacts to this by reducing the maximum charge current to stop the battery going into an over voltage fault. It progressively tapers down the charge current to 0A when the battery is completely full at 100% SoC.
<br><br>
<img width="640" alt="image" src="https://github.com/user-attachments/assets/f47f31c3-fe2e-4459-b157-5b6acdb2af0e" />
<br><br>
The max charge current then remains at 0A while the battery voltage stabilises and the cells balance. Charging does not resume until the SoC drops below 97%. This often results in questions about why the battery sits at 97% or 98% and doesn't charge - it is because it already charged to 100% and can only discharge while it is waiting for the SoC to drop below 97% before charging can start again.

<i>If you have the Energy Stats app, you can go to Settings, Battery and tick 'Show battery max charge current' to see the BMS Max Charge Current on your home page.</i>

<img width="176" alt="max charge currebnt" src="https://github.com/user-attachments/assets/b1326a53-e093-45ef-a766-a45d6863b1bb" />


## Battery Losses

Batery losses are modelled using an ideal battery with an internal resistance that results in power loss both when charging and discharging the battery. Typically, the internal resistance of a battery is around 0.072 ohms (basd on HV2600). So, if you have 2 batteries in series, the total resistance is 0.144 ohms. 6 batteries is 0.432 ohms etc.

Battery losses depend on the charge / discharge current being used. The power lost is I squared R (current squared x internal resistance). Here are 2 examples of working out the charging losses:

**SCENARIO A)**<br>
4 x HV2600 v2 batteries, being charged at 6kW to add 8kWh to the residual energy:
+ The inverter consumes 120W of the grid power, leaving 5.88kW of AC power
+ The DC battery charge power is 5.704kW after AC-DC conversion.
+ The BMS consumes 30W, leaving 5.674kW for battery charging.
+ With 4 x 54v, the nominal battery voltage is 216v, so the charge current is (5674W / 216V) = 26.3A.
+ The internal resistance is 4 x 0.07 = 0.288 ohms.
+ The power lost when charing is (26.3A x 26.3A x 0.288) = 199W.
+ The power added to the battery residual energy is (5674 - 199) = 5.475kW.
+ The battery loss is 199/5674 = 3.5%.
+ The battery efficiency is 96.5%.
+ The overall losses are (6000 - 5475) = 525W and the overall charging efficiency is (5475 / 6000) = 91.3%.
+ Adding 8kWh to the battery residual energy takes (8000Wh / 5475W x 60) = 88 minutes.
+ The overall energy losses are (525W x 88 / 60) = 0.770kWh

**SCENARIO B)**<br>
The same 4 batteries are charged with the maximum charge current set to 13A:
+ The charge power is 216V x 13A = 2.808kW.
+ The BMS consumes 30W, leaving 2.778kW.
+ The power lost charging the battery is (13A x 13A x 0.288) = 49W.
+ The power added to the battery residual energy is (2778 - 49) = 2.729kW.
+ The battery loss is 49W/2778W = 1.76%.
+ The battery efficiency is 98.2%.
+ The input power is (2808W / 0.97 + 120W) = 3.015kW.
+ The overall losses are (3015 - 2729) = 286W and the overall charging efficiency is (2729 / 3015) = 90.5%.
+ Adding 8kWh to the battery residual energy takes (8000Wh / 2729W x 60) = 176 minutes.
+ The overall energy losses are (286W x 176 / 60) = 0.839kWh

Battery efficiency and absolute losses appear marginally better with the higher charge current, but this is only due to the inverter operating power being included over a shorter time. In reality, the operating losses are incurred regardless of the charging time so the difference in overall efficiency is negligible. The same amount of charge is added in both cases, so there is no difference in battery throughput. Still, some regard lower charge current as beneficial to the battery health.

 


