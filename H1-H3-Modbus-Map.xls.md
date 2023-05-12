Spread sheet with the known Fox ESS Inverter modbus mappings:

[H1.H3.modbus.map.xlsx](https://github.com/TonyM1958/HA-FoxESS-Modbus/files/11466345/H1.H3.modbus.map.xlsx)

Changes log:

20/04/2023: updated 'Bat Volt' and 'Bat Current' to 'BatVolt' and 'BatCurrent' to match current running code<br>
21/04/2023: corrected addresses for InvTemp and AmbTemp<br>
21/04/2023: added Load Energy Total and Load Energy Today<br>
21/04/2023: added LAN addresses for Solar Enery Total ... Input Energy Today<br>
21/04/2023: added Inverter model and firmware versions address 10000/30000 - 10023 / 30023<br>
21/04/2023: added holding register addresses 32000 - 32023 as alias for 11069 - 11092<br>
21/04/2023: added BMS and battery version addresses 10019/30019 to 10027/30027<br>
22/04/2023: updated string lengths for model and serial number, sorted by holding register number<br>
23/04/2023: first draft addition of H3 tab to spread sheet and sync between H1 and H3, work in progress<br>
24/04/2023: updated H3 sensors, clean up temperature sensor names<br>

30/04/2023: added input registers for inverter date/time, max charge & discharge current and export limit settings

04/05/2023: added column to identify registers that are only available via RS485, not available via LAN on H1<br>
04/05/2023: updated Inverter State Code and Fault codes for H1<br>
05/05/2023: confirmed Inverter State Code at 31027<br>
07/05/2023: holding 31025/31026 are the same as input 11041/11042: BMS Max Charge/Discharge Current, added to H1 and H3<br>
08/05/2023: added Code tab with info on values for Work Mode, Inverter State and Fault Codes<br>
10/05/2023: updated 11013 = RPower In, 11019 = EPS RPower In<br>
11/05/2023: started updating with info from PDF - Work In Progress, some partial changes.<br>
12/05/2023: updated with addresses from PDF and fault code bit field mapping

