## Solar Panel Specifications

A typical solar panel electrical specification might look like this:

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/36833ff3-62da-4790-aa35-d0dc37cf4841)

The parameters are:

+ **Rated Maximum Power (Pmax):** the power output from the panel under standard test conditions
+ **Open Circuit Voltage (Voc):** the voltage presented by the panel when no current is being drawn
+ **Max Power Voltage (Vmp):** the voltage presented when the panel is delivering maximum power
+ **Short Circuit Current (Isc):** the current flow if the panel terminals are shorted together
+ **Max Power Current (Imp):** the current flow when the panel is delivering maximum power. Vmp * Imp = Pmax
+ **Temperature Coefficients:** the variation in the parameters with changes in temperature compared to STC (see below)

The characteristics show how the parameters vary with the level of light and temperature:

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/8509cb29-ddca-4253-bca8-a387df6774ef)

Parameters are usually provided for 2 conditions: Standard Test Conditions (STC, normally 1000w/m2 and 25c) and nominal operating cell temperature (NOCT, typically 800w/m2 and 20c).

### Temperature effects
Where the temperature coefficient is +ve, the parameter value increases with temperature, where it is -ve, the parameter value decreases. For this panel, there is a relatively small increase in current with temperature but a bigger fall in voltage so the maximum power from the panel falls as temperature increases.

The converse is also true: the maximum power increases with falling temperature, so you might get more power generated on a clear and cold winters day than on a clear summers day.

### String Voltage
When working out the overall voltage presented by a string of panels connected in series, both Vmp and Voc need to be considered. n * Vmp will be the voltage presented when maximum power is being drawn. However. n * Voc will be voltage presented if the inverter does not draw power from the panels if, for example, the power output from the inverter is limited or there is a grid fault.

# Optimisers


