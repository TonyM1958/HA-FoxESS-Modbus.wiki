From what I've seen so far, the following criterion must be met to avoid duplication of sensors when replacing one integration with another:

* The sensor names must match exactly, including case. For example, 'bms_kwh', 'BMS kwh' and BMS kWh' are all sensor distinct names
* The sensor must belong to the same integration. For example, 'Battery Voltage' created under the Modbus integraton does not match 'Battery Voltage' created under the Template integration
* The unique_id, where present, must match

HA sets the entity_id based on this criteria. Typically, this is sensor.<name> where <name> is the name in lower case with spaces replaced by underscore. For example, a sensor named 'Battery Voltage' will be given the entity id: sensor.battery_voltage

If any of these criteria are not met, HA creates an new entity ID, postfixed with underscore and an index number. For example, sensor.battery_voltage_2

For this integration, where possible:

* Sensor names should be proper case names with spaces e.g. Battery Voltage
* unique_id should be 'foxess_inv1_<name> e.g. foxess_inv1_battery_voltage

Obviously, where existing sensor names have already been created that do not follow this convention, the pre-exisitng sensor name should be retained for compatibility.

In cases where matching is not achieved or impossible e.g. where a template is used in place of an missing sensor, HA users will need to edit the resulting sensor names in Devices & Services / Entities to restore their history and relink their dashboard by removing the obsolete sensor (red status) and editing the new sensor entity_id to remove _2, _3 etc