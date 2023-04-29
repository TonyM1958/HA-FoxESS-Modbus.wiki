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

_** it has been reported that when the inverter is operating in this mode at the export limit and the PV power drops (due to clouds, for example), the inverter discharges the batteries to maintain export power. This has not (yet) been verified as reliable and repeatable (so far as I know)._

## Backup

In this mode, the inverter prioritises power allocation as follows:

1. Battery Charging
2. House Load
3. Export

The main goal of this mode is to keep the batteries charged so they can be used as EPS in the event of a grid supply failure. PV power generated is first used to charge the batteries. When the batteries reach 100% or the limit set for charge current, excess PV power will be used to supply the house load and where the power available exceeds the house load, power will be exported.

As with other modes, if the batteries are charged (or charge limited), the house load is met and the export limit is met, then the inverter will clip the PV power.
