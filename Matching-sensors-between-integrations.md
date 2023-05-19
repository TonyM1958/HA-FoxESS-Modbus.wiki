## Migrating between integrations

When you change integrations, you want to retain your sensor history and hook ups to things like the energy dashboard.

For this to work, before migrating, remove all the settings for the old integration from your configuration.yaml and restart HA. You can remove any old files that are no longer used if you wish. Do NOT remove old sensors in Settings, Devices & Services, Entities.

Install the new integration and restart HA.

Now go to Settings, Devices & Servies, Entities and review the sensors that are available:
+ Look for sensors that are no longer available. These have a red circle under status. You can select these sensors by ticking the box at the start of the line. Click Remove Selected and HA will remove any sensors in the list that are no longer being provided by your integration
+ Enter _2 in the search and look for sensors that now have the name of the sensors you just removed with _2 appended to the end. These are new sensors that replace the old ones, but HA has not joined them up correctly. Click on the sensor and then click on the gear in the dialogue that appears. Edit the name by removing _2 from the end and then click update. Do this until you have fixed all the sensors with _2 appended
+ Restart HA and go to Settings, Devices & Settings, Entities and check the status again for broken sensors. Click on your favourite sensor and check the history is displayed correctly.


## How it works

From what I've seen so far, the following criterion must be met to avoid duplication of sensors when replacing one integration with another:

* The sensor names must match exactly, including case. For example, 'bms_kwh', 'BMS kwh' and BMS kWh' are all distinct names
* The sensor must be created by the same integration. For example, 'Battery Voltage' created by the Modbus integraton will not match 'Battery Voltage' created by the Template integration
* The unique_id, where present, must match on both sensors

HA sets the entity_id based on this. Typically, the ID is sensor.<name> where <name> is the sensor Name in lower case with spaces and dashes replaced by underscore. For example, a sensor named 'Battery Voltage' will be given the entity id: sensor.battery_voltage

If any of these criteria are not met, HA creates an new entity ID, postfixed with underscore and an index number. For example, sensor.battery_voltage_2

For new sensors, where possible:

* Sensor names should be proper case names with spaces e.g. Battery Voltage so they appear correct when added to dash boards
* unique_id should be 'foxess_inv1_<name> e.g. foxess_inv1_battery_voltage

Obviously, where existing sensor names have already been created that do not follow this convention, the pre-exisitng sensor name should be retained for compatibility.

In cases where matching is not achieved or impossible e.g. where a template is used in place of an missing sensor, HA users will need to edit the resulting sensor names in Devices & Services / Entities to restore their history and relink their dashboard by removing the obsolete sensor (red status) and editing the new sensor entity_id to remove _2, _3 etc