EPS or Emergency Power Supply is an option with Fox ESS inverters. It is a separate output from the inverter that is generated using the batteries when grid power is lost.

## EPS Connection

You need to specifically wire the inverter EPS output to loads that you want to power when the grid is lost. You cannot use EPS to power your whole house through your grid connection / consumer unit. You should note that:

* EPS output is limited to the power rating of your inverter
* Inductive loads, such as motors, can cause the EPS circuit to trip

More detail on the type of loads and switching that is required are provided in the [inverter user manual]

There are 2 main operating modes supported by EPS:

### Internal Bypass mode:

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/c73b8444-8909-4455-bc7f-96c53a928f5b)

In this mode, an internal bypass relay is used and the load is wired via a breaker into the EPS output. The advantages of this are:
+ Minimal external hardware
The disadvantages are:



### External Bypass mode:

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/fba5fb18-9bfd-482a-b387-02c68dfa25e7)



## EPS Configuration
There are a number of inverter settings that configure EPS:
+ Enable / Disable: determines if the EPS output is active
+ Bypass mode: determines if the internal or external bypass switch is being used
+ UPS mode: keeps EPS active through grid power cycles

