Updated firmware on newer inverters now allows you to set import limits on the inverter. This works by measuring the current and power at the grid CT clamp (CT1) and limiting the power used by the inverter when charging the battery.

These settings are provided so you don't blow your supply fuse when charging your battery. Blowing your fuse is bad as you won't have any grid power and won't be able to restore power without calling out an engineer from your network supplier (DNO).

## Adjusting the Import Power Limit
To understand how to set your import limit, you need to know a couple of things:

* Your grid supply fuse rating. This is usually stamped on the fuse, where the supply cable enters. Common ratings are 60A, 80A or 100A. ENA are in the process of standardising installations at 80A. If you are not sure what your fuse rating is, you should assume it is 60A.

* What loads, if any, may be hidden from your inverter. Typically, this would mean an EV charger that has been wired up so it does not use your house battery when charging your car. This is important because your inverter does not know if your EV charger is active so you need to set your import limit lower to avoid blowing your supply fuse.

The table below provides some guidance on what you might set for your import limit, based on your supply fuse, any hidden loads and how close to your fuse rating you want to run:
<br><br>
<img width="474" height="175" alt="image" src="https://github.com/user-attachments/assets/0390bed9-8697-404f-9ec7-6f397955f8d2" />
<br><br>
This is based on a supply of 220v because your supply voltage will drop when you draw maximum power and this increases the current for a given power. The de-rating correspond to a maxmimum of 95%, 90% and 85% of your supply fuse rating.

## Adjusting the Import Current Limit
On most inverters, there are 2 settings that control the import limit - current and power. These work together so the lowest setting will apply. With the latest Fox app, end users can adjust the Import Power Limit, while the Import Current Limit remains an installer only option.

Both settings can be checked on the inverter front panel via Settings, 0000, On Grid, Export Control, ImportLimitCurrent / ImportLimitPower.

The Import Current Limit is important as this will limit the power that can be drawn to charge your battery if it is set too low. This should be set by your installer