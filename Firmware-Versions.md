# H1 / AC1 with HV2600 v2:

These are my firmware versions, installed in September / October 2023:

<img src="https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/72e5a40e-88db-4b98-b1e3-5468f45add91">

Updated in March 2024:

<img src="https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/c30b1629-f076-4de9-abdd-1a9235f4fc75">

## Problems after upgrading

A common problem, following an inverter firmware upgrade, is that the inverter CT clamp is disabled. It isn't clear why this happens, but its possible this is done as part of the upgrade to effectively put the inverter into a passive mode. If the inverter does not output power to your house following a firmware update:

+ Go to the inverter front panel
+ Press Back so the inverter menu appears
+ Go to Setting and enter your password (default is 0000)
+ Go to Features, Meter/CT, Set, CT
+ Enter to set

