EPS or Emergency Power Supply is an option with Fox ESS inverters. It is a separate output from the inverter that is generated using the batteries when grid power is lost.

## EPS Connection

You need to specifically wire the inverter EPS output to loads that you want to power when the grid is lost. You cannot use EPS to power your whole house through your grid connection / consumer unit. You should note that:

* EPS output is limited to the power rating of your inverter
* Inductive loads, such as motors, can cause the EPS circuit to trip

More detail on the configuration, type of loads and switching that is required are provided in the [Fox ESS H1/AC1(G2) User Manual](https://github.com/TonyM1958/HA-FoxESS-Modbus/files/11573269/10-500-10023-01.H1AC1.G2.User.manual.pdf)

### Internal Bypass mode:

Internal bypass mode is also known as UPS mode with later inverter firmware. This is because the EPS port on the inverter is powered from the grid when grod power is available and is powered by the inverter when grid power is not available. Although it is called UPS mode, there is a switch over time of up to 1 second so this mode may not keep devices powered as it switches. For sensitive devices (such as a computer or router) that you don't want to reboot during switch over, you may need to use an external UPS.

<img src="http://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/c73b8444-8909-4455-bc7f-96c53a928f5b">


### External Bypass mode:

External bypass mode uses a separate (external) switch to connect the EPS circuits to grid power when available and to the inverter EPS port when grid power is not available.

<img src="http://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/fba5fb18-9bfd-482a-b387-02c68dfa25e7">


## EPS Wiring (internal bypass mode)

Fox provides 2 diagrams detailing how to wire the inverter for EPS when using the internal bypass mode:

<br>
<img src="http://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/877c011e-5284-4ed8-b8c5-6124b1f1233b">

Alternatively:

<br>
<img src="http://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/e16b7555-0199-4d00-b710-4d50f60293cb">

Internal bypass mode should not be used for hard wired EPS loads. It is only suitable for Class 2 devices (ones that are double insulated and do not require an earth connection).

## EPS Wiring (external bypass mode)

Where higher loads or whole house EPS is required with Class 1 appliances, an external change-over or automatic transfer switch must be used with an local earth rod.

The main consideration here is how EPS N is connected to local E when the inverter is operating off-grid for Class 2 installations (where applicances are not double insulated and EPS N must be bonded to local E).

In the UK, it is illegal to connect an off-grid power supply to any of the incoming grid connections - this is to avoid the potential for electric shock when engineers are working on the incoming cable and are expecting it will not be made live by the consumer. This includes not connecting EPS N to grid E when operating off-line. To achieve this, the following are required:

+ a local earthing rod to ensure the earth conductors remain at ground potential in all normal and fault conditions
+ a switch that links EPS N to local earth when the inverter is operating off-grid
+ a switch that disconnects grid E from EPS N when the inverter is operating off-grid

Some new Fox inverters (mid 2024 onwards) include an internal relay to provide EPS N and local earth bonding when off-grid. However, most older inverters require this to be provided externally as part of the switching arrangement. There are various ways that this can be done so you should consult your installer or electrician.

An example arrangement with a 3 pole change-over switch is illustrated below to help you understand the functionality:

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/974c4631-961a-406d-a44c-70c65f2637e8)

During normal operation, the 3 pole change-over switch is in the 'up' position. Main and EPS loads are fed from the grid supply via the main and EPS consumer units respectively. Grid E is connected to the local earth (PME as recommended in 18th Edition wiring regulations).

In EPS mode, the 3 pole change-over switch is in the 'down' position. Loads connected to the main consumer unit are not powered. EPS loads are fed from the inverter via the EPS consumer unit. The third pole of the change-over switch disconnects grid E from local earth and connect EPS-N to local earth.

The change-over switch can be manual or automatic. An automatic switch is held in the 'up' position when the grid supply is present and drops to the 'down' position when the grid supply is lost.

Local regulations and established working practices must be followed at all times. Class 2 EPS installations should not be undertaken as a DIY job.



## EPS Configuration
Inverter settings that configure EPS include:
+ Enable / Disable: determines if the EPS output is active
+ Bypass mode: determines if the internal or external bypass switch is being used
+ UPS mode: keeps EPS active through power cycles

