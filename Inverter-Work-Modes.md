Fox inverters can be set to a number of different work modes. These are:

## Self Use
In this mode, the inverter prioritises power allocation as follows:

1. House Load
2. Battery Charging
3. Export

The inverter determines the house load using the CT clamp or meter that measures the incoming grid supply current. The primary goal is to keep the supply current at or around 0A by pushing enough power into the house to stop the current draw from the grid. It does this using power generated from PV or at night, by drawing power from the batteries.

If the house load is being supplied from PV and there is power remaining, the inverter will use excess PV power to charge the batteries.

When the batteries are full, the inverter will send excess PV power into the house. If this exceeds the house load, power flows back out into the grid as export. The inverter monitors the power being exported via the CT clamp or meter on the incoming supply.

If there is an export limit set and this is achieved, or if the inverter reaches it maxiumum output, and the batteries are full, it will back off the power being generated from PV (known as clipping).

## Feed In First

In this mode, the inverter prioritises power allocation as follows:

1. House Load
2. Export 
3. Battery Charging 

The house load is still met first in feed in first mode because the load is a shunted across the grid supply, so the inverter cannot export without first satisfying the house load. Where there is no PV power e.g. at night, the inverter will supply the house load from the batteries and there will be no export.

If there is an export limit set on the inverter, and there is still excess PV power, the inverter will use the excess to charge the batteries. Once the batteries are fully charged, the inverter will clip the PV power to match the house load and export limit.

_When you are export limited and operating in Feed In First work mode, it appears to be benfecial to have space in your batteries. The inverter stores excess solar generation in the battery and recovers this during breaks (e.g. clouds pass over), maintaining your export. This maximises your energy export and reduces the clipping that happens when your batteries are full._

## Backup

In this mode, the inverter prioritises power allocation as follows:

1. Battery Charging
2. House Load
3. Export

The main goal of this mode is to keep the batteries charged so they can be used as EPS in the event of a grid supply failure. PV power generated is first used to charge the batteries. When the batteries reach 100% or the limit set for charge current, excess PV power will be used to supply the house load and where the power available exceeds the house load, power will be exported.

If the batteries are charged (or charge limited), the house load is met and the export limit is met, then the inverter will clip the PV power.

## Weak Grid Adjust

The term weak grid is commonly used in the industry to refer to a grid supply with a relatively high source impedance. As such, it may be subject to significant grid voltage and frequency variations that can cause stability problems for grid tied inverters.

A fourth work mode appears on H1 inverters, labelled Weak Grid Adjust. It is not known what this mode might do.

## Power Station

This mode appears on [Fox ESS Cloud](https://www.foxesscloud.com) but is not available on any inverters at this time, so far as I know.

Fox describe this as follows: "The energy of the battery is used to suppress the output power instability cause by the unstable output of the photovoltaic panels, so the power output of the inverter reaches the ideal power curve".

In other words, the battery is discharged to maintain a given level of output power - it's not yet clear how this might be configured.

## Peak Shaving

Peak Shaving relates to an alternative tariff that may be applied to industrial rather than domestic grid users. These tariffs are not based on kWh usage but apply banded charges based on the maximum power demand in a given period (the point being that additional grid generation has to be started up as demand increases, so there is benefit in maintaining a steady demand).

This mode appears on [Fox ESS Cloud](https://www.foxesscloud.com) but is not available on any inverters at this time, so far as I know.

Fox describe this as follows: "A peak shaving limit must be set by adjusting 'import limit' to the desired value. We can increase the peak shaving support uptime by setting 'threshold SoC'. When the battery is above the 'threshold SoC', the system will work in self-use mode. When the battery is below the 'threshold SoC' the peak shaving function will be the priority and the system will only provide power from the battery when the 'import limit' is exceeded. When below the 'threshold SoC', the system will charge from the grid when there is available power without exceeding the 'import limit' to ensure peak shaving for extended periods. If the 'import limit' is exceeded constantly for an extended period of time, the peak shaving function can only guarantee successful operation while energy remains in the battery. If the battery designated 'low level' is reached, the peak shaving function will cease".

The settings referred to here do not appear in the current inverter settings. The 'import limit' applies to the grid consumption power. The 'threshold SoC' could be a new setting, or could refer to the current Max SoC setting. When the battery is above this, self use mode will aim to reduce grid consumption to zero using the battery to supply the house load. If the battery drops below the threshold, peak shaving is activated and the grid 'import limit' is applied and the inverter outputs power to maintain the import limit (similar to self use, but with a higher standing grid usage). If there is spare power (i.e. the house load is less than the import limit) and the battery is below the threshold, the inverter draws the remaining power from the grid to charge the battery back up to threshold. The designated 'low level' refers to the current Min SoC On Grid setting.

There is one significant assumption here - that the inverter is capable of supplying the peak house load - however, this might not be the case and if the inverter output power is exceeded, power will be drawn from the grid regardless. Nevertheless, it would be beneficial for the grid if peak power demands were removed and replaced with a lower, more consistent, power demand. The problem is, today, electricity tariffs do not encourage this.


## Using automation to change work modes

If you are using this Home Assistant integration, you can automate changing the work mode using the example yaml code below.

 _If you are using a different integration, the setup will be different - always check for information specific to your integration._

* Go to Settings, Automations and click on CREATE AUTOMATION and select 'Create new automation'
* Click the 3 dots in the top right hand corner and select 'Edit in YAML'
* Delete the default YAML code and then copy and paste the following code. This changes Self Use to Feed In First, triggered at 11am:
```
alias: Set Feed In First at 11am
description: Change inverter work mode to Feed In First
trigger:
  - platform: time
    at: "11:00:00"
action:
  - service: modbus.write_register
    data:
      hub: FoxESSInverterModbus
      address: 41000
      slave: 247
      value: 1
mode: single
```
* Click Save
* Click RENAME to set the name of the automation
* Click the arrow at the top left hand corner to return to Automations

* Repeat this process, using the following code to create an automation that changes Feed In First to Self Use, triggered at 7pm:
```
alias: Set Self Use at 7pm
description: Change inverter work mode to Self Use at 7pm
trigger:
  - platform: time
    at: "19:00:00"
action:
  - service: modbus.write_register
    data:
      hub: FoxESSInverterModbus
      address: 41000
      slave: 247
      value: 0
mode: single
```

Click on an automation to change the time or add further conditions etc.

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/a740f14b-2c3b-48a1-9e71-e9e127d63aca)


If you want to manually change work mode outside the set times, just go to Settings, Automations and click on the 3 dots and select Run.