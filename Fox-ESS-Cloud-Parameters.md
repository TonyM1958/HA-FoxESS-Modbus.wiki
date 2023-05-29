## Single Phase and Three phase naming
The site caters for both single phase and three phase inverters and some values are presented as 3 phases:
+ R (or L1) is the Reference phase in a 3 phase system or the Live connection in a single phase system
+ S (or L2) is the Secondary phase in a 3 phase system
+ T (or L3) is the Tertiary phase in a 3 phase system

In general, for single phase systems, R values are used. For example, RVolt is the grid voltage.

## Solar Panels
While the majority of inverters have 2 PV inputs, some have up to 4 string input voltages / MPPTs. Each MPPT measures 3 values at the input to the inverter:
+ **PVn Volt**: the DC voltage being presented by each of the PV strings 1,2,3 and 4 in volts (V)
+ **PVn Current**: the DC current flowing through each of the PV strings 1,2,3 and 4 in Amps (A)
+ **PVn Power**: the power from each of the PV strings 1,2,3 and 4 in kilowatts (kW)

## Grid Output

+ **RVolt, SVolt, TVolt**: the AC voltage on the grid output from the inverter in volts (V). Only RVolt is active for single phase inverters
+ **RCurrent, SCurrent, TCurrent**: the AC current flowing in the grid output from the inverter in amps (A). Only RCurrent is active for single phase inverters
+ **RFreq, SFreq, TFreq**: the frequency of the grid output in hertz (Hz). Only RFreq is active for single phase inverters
+ **RPower, SPower, TPower**: the AC power flowing into the grid output from the inverter in kilowatts (kW). Only RPower is active for single phase inverters

## EPS Output

+ **EPS-RVolt, EPS-SVolt, EPS-TVolt**: the AC voltage on EPS output from the inverter in volts (V). Only EPS-RVolt is active for single phase inverters
+ **EPS-RCurrent, EPS-SCurrent, EPS-TCurrent**: the AC current flowing in the EPS output from the inverter in volts (V). Only EPS-RCurrent is active for single phase inverters
+ **EPSPower, EPS-RPower, EPS-SPower, EPS-TPower**: the AC power flowing into the EPS output from the inverter in kilowatts (kW). Only EPS-RPower is active for single phase inverters

## Power Monitoring

+ **Output Power**: the true power being output by the inverter in kilowatts (kW)
+ **Reactive Power**: the reactive power being output by the inverter in kilovolt-amps reactive (kVAR)
+ **Power Factor**: the ratio of the true power output in kilowatts (kW) divided by the apparent power output in kilovolt-amps (kVA)
+ **LoadPower, LoadsRPower, LoadsSPower, LoadsTPower**: the AC power flowing into the house load in kilowatts (kW). Only LoadPower is active for single phase inverters
+ **Meter Power, Meter RPower, Meter SPower, Meter TPower**: the power being read by the grid meter or current clamp CT1 in kilowatts (kW).
+ **Feed In Power**: the power being exported back to the grid as measured when CT1 / Meter 1 is negative in kilowatts (kW)
+ **Grid Consumption Power**: the power being consumed from the grid, measured when CT1 / Meter 1 is positive in kilowatts (kW)
+ **Meter2 Power**: the power being read by meter 2 or current clamp CT2 in kilowatts (kW).

## Battery
+ **SoC**: State of Charge for the battery. The percentage of the battery capacity that is available
+ **InvBatVolt**: the DC battery voltage, measured by the inverter in volts (V)
+ **BatVolt**: the DC battery voltage, measured by the BMS in volts (V)
+ **InvBatCurrent**: the DC current flowing from the battery, measured by inverter in amps (A)
+ **BatCurrent**: the DC current flowing from the battery, measured by the BMS in volts (V)
+ **InvBatPower**: the power being drawn from the battery by the inverter in kilowatts (kW). Negative when the battery is being charged
+ **ChargePower**: power used to charge the battery in kilowatts (kW). This follows InvBatPower when it is negative.
+ **Discharge Power**: power taken from the battery in kilowatts (kW). This follows InvBatPower when it is positive.

## Temperatures
+ **Ambient Temperature**: the temperature inside the inverteer, also known as Inner Temperature
+ **Inv Temperature**: the temperature of the vanes on the back of the inverter
+ **Bat Temperature**: the temperature of the BMS, also known as BMS temperature
+ **Boost Temperature, DSP Temperature, Charge Temperature**: usually zero, not used
