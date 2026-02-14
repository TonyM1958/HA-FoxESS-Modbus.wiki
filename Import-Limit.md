Updated firmware on newer inverters now allows you to set import limits on the inverter. This works by measuring the current and power at the grid CT clamp (Meter1 / CT1) and limiting the power used by the inverter when charging the battery.

These settings are provided so you don't blow your supply fuse when charging your battery and running your normal house loads. Blowing your fuse is bad as you won't have any grid power and won't be able to restore power without calling out an engineer from your network supplier (DNO).

## Adjusting the Import Power Limit
To understand how to set your import limit, you need to know a couple of things:

* Your grid supply fuse rating. This is usually stamped on the fuse, where the supply cable enters. Common ratings are 60A, 80A or 100A. ENA are in the process of standardising installations at 80A. If you are not sure what your fuse rating is, you should assume it is 60A.

* What loads, if any, may be hidden from your inverter. Typically, this would mean an EV charger that has been wired up so it does not drain your house battery when charging your car. This is important because your inverter does not know if your EV charger is active so you need to set your import limit lower to avoid blowing your supply fuse.

The table below provides some guidance on what you might set for your import limit, based on your supply fuse, any hidden loads and how close to your fuse rating you want to run:
<br><br>
<img width="600" height="183" alt="image" src="https://github.com/user-attachments/assets/c9bc88be-1917-4e60-b0ec-9f010213f362" />
<br><br>
This is based on a supply of 220v because your supply voltage will drop when you draw maximum power and this increases the current for a given power. The use corresponds to a maxmimum current of 100%, 95%, 90% or 85% of your supply fuse rating. Lower values will reduce the stress on your fuse - if you expect sustained higher power draws, you should lower the maximum use to protect your supply fuse.

There are no values given for using an EV charger with a 60A supply. You can use a granny charger but you will need to get your supply upgraded to at least 80A before installation of a wall mounted 7kW EV charger.

## Adjusting the Import Current Limit
On most inverters, there are 2 settings that control the import limit - current and power. These work together so the lowest setting will apply. With the latest Fox app, end users can adjust the Import Power Limit, while the Import Current Limit remains an installer only option.

Both settings can be checked on the inverter front panel via Settings, 0000, On Grid, Export Control, ImportLimitCurrent / ImportLimitPower.

The Import Current Limit is important as this will limit the power that can be drawn to charge your battery if it is set too low. This should be set by your installer at a level below your supply fuse rating after allowing for any hidden EV charger.

For example, if you have an 80A supply fuse, the value should be less than 80A. But, if you have a 7.2kW EV charger that is hidden, this would be reduce by 33A, so the value would be less than 47A.

## G100 State 3
If your import limit is set lower than your house load (without the house battery charging but possibly with your EV charging), your inverter may stop with the fault G100 State 3. This happens when the import limit is exceeded and the inverter is unable to reduce it's power consumption to correct this.