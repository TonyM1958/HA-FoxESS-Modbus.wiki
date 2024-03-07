Spread sheet with the known Fox ESS Inverter modbus mappings and fault codes:

[modbus.map.xlsx](https://github.com/TonyM1958/HA-FoxESS-Modbus/files/14406399/modbus.map.xlsx)

Changes log (reverse chronological order):

24/02/2024: Updated info on registers for H1 and H1-G2<br>
28/01/2024: Added remote control registers for H1 / H3<br>
21/10/2023: Added work mode decodes for ForceCharge and ForceDischarge<br>
13/08/2023: Update to H3 registers after testing with Cosmico89 (thanks)<br>
11/07/2023: added HV BMS v1 decode info<br>
21/06/2023: align unique id with foxess_modbus<br>
02/06/2023: updated with AIO-H1-2023 registers - tbc<br>
28/05/2023: changed sensors for grid charge from binary to int16<br>
24/05/2023: add info from KH modbus, including BMS and battery serial nos<br>
22/05/2023: updated after full review of KH register scan<br>
21/05/2023: tentative changes from KH register scan<br>

19/05/2023: fix migration problem by renaming InvBatPower back to Battery Discharge Power<br>
15/05/2023: add more holding register addresses, tag addresses available on LAN, RS485 or BOTH<br>
14/05/2023: tidy up names and coded sensors, added decoded sensor names<br>
13/05/2023: updated after test code with new input registers run to validate against H1<br>
12/05/2023: updated with addresses from PDF and fault code bit field mapping<br>
11/05/2023: started updating with info from PDF - Work In Progress, some partial changes.<br>

08/05/2023: added Code tab with info on values for Work Mode, Inverter State and Fault Codes<br>
05/05/2023: confirmed Inverter State Code at 31027<br>
04/05/2023: added column to identify registers that are only available via RS485, not available via LAN on H1<br>

30/04/2023: added input registers for inverter date/time, max charge & discharge current and export limit settings

24/04/2023: updated H3 sensors, clean up temperature sensor names<br>
23/04/2023: first draft addition of H3 tab to spread sheet and sync between H1 and H3, work in progress<br>
22/04/2023: updated string lengths for model and serial number, sorted by holding register number<br>
21/04/2023: added Load Energy Total and Load Energy Today<br>
21/04/2023: added LAN addresses for Solar Enery Total ... Input Energy Today<br>
21/04/2023: added Inverter model and firmware versions address 10000/30000 - 10023 / 30023<br>
21/04/2023: corrected addresses for InvTemp and AmbTemp<br>
20/04/2023: updated 'Bat Volt' and 'Bat Current' to 'BatVolt' and 'BatCurrent' to match current running code<br>


## Using Modpoll to probe registers

Download this file, open Studio Code Server and drop it into your CONFIG folder in Home Assistant: 
[modpoll.tar.gz](https://github.com/TonyM1958/HA-FoxESS-Modbus/blob/main/modpoll.tar.gz)

Open a terminal session and run these commands:

```
tar -xzf modpoll.tar.gz
cd modpoll
ls -l
```

The result should look like this:

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/3e1d5495-fbe0-44b8-ab2a-b13d175f298e)






