Fox inverters can be set to one of three work modes. These are:

## Self Use
In this mode, the inverter prioritises power allocation as follows:

1. House Load
2. Battery Charging
3. Export

The inverter determines the house load using the CT clamp or meter that measures the incoming grid supply current. The primary goal is to keep the supply current at or around 0A by pushing enough power into the house to stop the current draw from the grid. It does this using power generated from PV or by, at night, for example, by drawing power from the batteries.

If the house load is being supplied from PV and there is power remaining, the inverter will use excess PV power to charge the batteries so it can deliver the house load later.

When the batteries are full, the inverter will send excess PV power into the house. As this exceeds the house load requirement, power flows back out into the grid as export. The inverter monitors the power being exported via the CT clamp or meter on the incoming supply.

If there is an export limit set and this is achieved, or if the inverter reaches it maxiumum output, and the batteries are full, it will back off the power being generated from PV (known as clipping).

## Feed In First

In this mode, the inverter prioritises power allocation as follows:

1. House Load
2. Export 
3. Battery Charging 

It may be a surprise that the house load is met first in feed in first mode, but the load is a shunted across the grid supply, so the inverter cannot export without first delivering the house load. Where there is no PV power e.g. at night, the inverter will supply the house load from the batteries.

Once the house load is met, excess PV power will be exported.

If there is an export limit set on the inverter, and there is still excess PV power, the inverter will use the excess to charge the batteries. Once the batteries are fully charged, the inverter will clip the PV power to match the house load and export limit.

_When you are export limited and operating in Feed In First work mode, it appears to be benfecial to have space in your batteries. The inverter stores excess solar generation in the battery and recovers this during breaks (e.g. clouds pass over), maintaining your export. This maximises your energy export and reduces the clipping that happens when your batteries are full._

## Backup

In this mode, the inverter prioritises power allocation as follows:

1. Battery Charging
2. House Load
3. Export

The main goal of this mode is to keep the batteries charged so they can be used as EPS in the event of a grid supply failure. PV power generated is first used to charge the batteries. When the batteries reach 100% or the limit set for charge current, excess PV power will be used to supply the house load and where the power available exceeds the house load, power will be exported.

As with other modes, if the batteries are charged (or charge limited), the house load is met and the export limit is met, then the inverter will clip the PV power.

## Power Station

This mode appears on [Fox ESS Cloud](https://www.foxesscloud.com) but is not available on any inverters at this time, so far as I know. The assumption is that this mode would cause the inverter to maintain the export limit (or inverter power limit) using the battery when needed. In effect, this mode could enable force discharge to the level set as the export limit.

## Peak Shaving

This mode appears on [Fox ESS Cloud](https://www.foxesscloud.com) but is not available on any inverters at this time, so far as I know. Peak Shaving relates to an alternative tariff that may be applied to industrial rather than domestic grid users. These tariffs are not based on kWh usage but apply banded charges based on the maximum power demand in a given period (the point being that additional grid generation has to be started up as demand increases, so there is benefit in maintaining a steady demand). Peak Shaving work mode allows you to limit your grid consumption to a set level with th inverter intervening if load demand goes above that level, thus shaving off demand peaks.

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
condition:
  - condition: state
    entity_id: sensor.work_mode
    state: Self Use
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
* Click the arrow at the top lefy hand corner to return to Automations

* Repeat this process, using the following code to create an automation that changes Feed In First to Self Use, triggered at 7pm:
```
alias: Set Self Use at 7pm
description: Change inverter work mode to Self Use at 7pm
trigger:
  - platform: time
    at: "19:00:00"
condition:
  - condition: state
    entity_id: sensor.work_mode
    state: Feed In First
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