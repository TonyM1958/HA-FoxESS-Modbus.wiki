There are a number of parameters that control the state of charge of the batteries attached to the inverter. These are:

## State of Charge (SoC)
This is a representation of the amount of charge held by the batteries, expressed as the % of battery energy divided by battery capacity. The BMS monitors the batteries and, internally, maintains an estimate of the maximum battery capacity in order to calculate. When connected via RS485, you can read the amount of energy the BMS thinks is stored in the batteries, using the sensor called 'bms_kwh_remaining'. In a lot of cases, you find that the maximum amount of energy that the BMS can store in the batteries is around 90% of the specified capacity due to variations in the amount of charge across different cells.

For example, with 4 x HV2600, the individual battery capacity is 2.56kWh, giving a theoretical capacity of 10.24 kWh. In practice, when the battery State of Charge given is 100%, you will find the bms_kwh_remaining tells you you have around 9.22 kwh.

## Minimum State of Change (Min Soc)
Normally set to 10%.

Completely discharging the batteries can lead to damage and render the battery unusable. So, there is a nominal level or minimum state of charge where the batteries stop being used / discharged. Note that for 4 x HV2600 with a nominal capacity of 10.24 kWh, 90% usable and 10% minimum state of charge, the effective usable capacity is 80% or 8.34 kWh.

## Minimum State of Charge On Grid (Min Soc On Grid)

Also normally set to 10%.

This is a secondary setting for the minimum state of charge when grid power is present. For the most part, this is the setting that determines when the batteries will stop being used. Setting this higher than 10% will reserve battery power for a grid outage. For example, if you set Min Soc On Grid to 20%, the inverter will stop supplying power from the batteries at 20% and the house load will be supplied from the grid. If there is a grid outage, the batteries could be used (via an EPS switch) to supply emergency power until the battery charge drops to 10%.

## Force Charge from Grid
This setting causes the inverter to charge the batteries from the grid during the associated time window e.g. Force Charge 02.00 - 04.55. During the time window, the inverter will not supply the house load, but will instead draw power from the grid to charge the batteries. Once the battery is charged, the inverter will maintain the level of charge and will not supply the house load from the battery until the time window ends. This is useful if, for example, you wish to charge an EV, as the power will come from the grid and not discharge the batteries.

## Force Charge
In addition to Force Charge from Grid, it is possible to set a time window for force charge only. During the time window, the inverter will not discharge the batteries and the house load will be met from the grid. This is useful if, for example, you have a cheap rate tariff that you wish to use to run appliances or charge an EV but do not wish to charge (or discharge) the batteries, such as during summer when all charging might be done during the day from PV.

_Note: the enable force charge setting does not actually exist in the inverter hardware. The inverter settings simply have the start and end time. Force charge is disabled when both the start and end times are zero._

## Maximum State of Charge (Max Soc)
This setting can be made via the inverter front panel. More correctly, it probably should be called Max Soc On Grid, as this sets the maxiumu state of charge when the batteries are being force charged. Normally, this is set to 100% so that, when you force charge, the batteries are charged to 100%. Lowering this value allows you to part charge the batteries to reduce the amount of grid power you consume, such as during summer.

## Charge Current
By default, the battery charge current will be set to allow the inverter to deliver it's maximum power output when charging the batteries. For example, with a 6kW inverter and 4 x HV2600 with a nominal battery voltage of 52v, the overall battery voltage is 208v and the charge current is around 28A (208v x 28A = 5.8kW). With around 8.3 kWh usable battery capacity, the charge time at 5.8kW is around 90 minutes.

The maximum charge current can be changed via the inverter front panel. Reducing this setting limits the current (and hence power) that the inverter is allowed to use when charging the batteries. There are concerns that charging the batteries at maximum current may lead to cell imbalance, higher temperatures and reduction in battery capacity and performance. Limiting the battery current when PV power is plentiful (e.g. summer) means the batteries get a longer more gentle charge (referred to as trickle charging).

The downside to doing this is a longer charge time. Taking the example above and limiting the charge current to 13A, the charge power is 2.7kW. With 8.3 kWh usable capacity, the charge time increases to around 3 hours.

Limiting the power used for charging can also enhance the amount of power available for export, although this could also lead to clipping if the inverter also has an export limit set.

## Cell Imbalance
With an RS485 connection to the inverter modbus, you can see BMS sensors that monitor the battery cell voltages. Each cell is approx. 3.32v and there are 16 cells in series per battery (16 x 3.32 = 53.1v per battery). The BMS reports the highest and lowest cell voltages (sensor.bms_cell_mv_high and sensor.bms_cell_mv_low). The values of the cell voltages vary with the level of charge but the difference between the highest and lowest cell voltages indicates how well balanced the cell (and batteries) are. To make it easier to monitor this, I calculate the cell imbalance as a % with this template:

```
    # calculate cell imbalance as % using the difference between min and max cell voltage
    - name: "Battery Cell Imbalance"
      unique_id: foxess_inv1_battery_cell_imbalance
      unit_of_measurement: "%"
      state: >
        {% set cell_high = states('sensor.bms_cell_mv_high') | float(default=-1) %}
        {% set cell_low = states('sensor.bms_cell_mv_low') | float(default=-1) %}
        {% set imbalance = ((cell_high - cell_low) | abs) / (cell_high + cell_low) * 200 %}
        {% set imbalance = 'Unavailable' if cell_high <= -1 or cell_low <= -1 else imbalance | round(2) %}
        {{ imbalance }}
```

WHen there are significant charge or discharge currents through the batteries, the cell imbalance can peak in the region of 2% to 3% for a short time, but then generally settles to around 0.2%.

## Battery Problem Diagnosis
If you think you have a problem with your batteries, you can do some simple diagnostics if you have a multimeter.

Fox ESS specifies a test as part of the installation of the batteries: measuring the overall battery voltage prior to system switch on. The expected range of the battery voltage is 52v x n +/- 10v. For example, if you have 4 x HV2600, this means a typical battery voltage of 208v with a range between 198v and 218v. If you have 6 x HV2600, the typical battery voltage is 312v with a range of 302v to 322v.

If you need to delve deeper into battery performance and capacity, you can split the stack apart and check / charge specific batteries:

+ To help track your batteries, number the packs starting from the BMS, 1 to 4 going top to bottom and then 5 to 8 going bottom to top, depending how many you have.
+ You can now switch off, break the stack apart and measure the voltage presented by each battery, record it and track it against the level of charge. A fully charged HV2600 battery is expected to present a voltage between 53.1v and 53.4 volts.
+ If you find batteries with a significantly lower voltage, you can manually balance the batteries by separating them from the rest of the stack and connecting them to the BMS (minimum of 2 batteries), setting the DIP switch correctly (n-2) and charging / checking until they show the same voltage as the others.
+ Once the batteries all measure the same voltage, you can rebuild the stack and charge / discharge them together.

Each time you make a change, it may take a while for the BMS SoC to recalibrate as it works out the capacity of the attached batteries. Monitoring the battery current can help you work out when the BMS is charging the batteries.

After you rebuild the stack, you can monitor cell imbalance if you are connected to the inverter RS485 modbus (see above).
