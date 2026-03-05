## Things you need:
1. Size of your solar array and your inverter in kw
2. MCS certificate for your installation
3. Letter from your DNO showing the approval for export
4. Export MPAN for your smart meter

Typically, the size of your solar array will be larger than the size of your inverter. The size of the inverter determines the maximum amount of power you can generate to power your house and/or export and therefore get paid for. You need this to work-out your pay back / value for money.

## Certification and Approvals

To be paid for export, your installation needs to be [MCS](https://mcscertified.com/) certified. Your installer should have provided an MCS certificate as part of their handover pack. This will detail your Total Installed Capacity (TIC), Declared Net Capacity (DNC) and your estimated annual generation.

To export to the grid, you need DNO approval to connect generation equipment (see [ENA](https://www.energynetworks.org/) for more info for your region). There are several categories of [approvals](https://www.energynetworks.org/operating-the-networks/connecting-to-the-networks/connecting-generation-to-the-electricity-networks):

+ G98 approval can be applied for post-installation and allows you to export up to 3.68kW. This is the most common approval that installers go for as it does not delay installation. However, it limits the amount you can export (and get paid for).
+ G99 approval is applied for prior to installation and can take some time. The amount you can export will normally be linked to the size of your planned installation. Export approvals for 6kW with single phase supplies or 10kW with three phase supplies are not unusual.
+ G100 is a special form of G99 approval. In addition to an export limit, this approval requires a physical export limiting device to be installed.

Your inverter will also need to be on the ENA [type test register](https://www.ena-eng.org/gen-ttr/). The DNO will make a charge for approval and provide a signed letter that states what approval has been granted. 

If you have G98 approval but your solar array / inverter is larger than 3.68 kW, an export limit may have been set on your inverter by your installer. Once you hit this limit, the inverter will back-off the power it generates from your solar array regardless of the size.

## Getting Setup

Once you have the relevant documents, you can apply to an energy supply company for an export tariff under the Smart Export Guarantee scheme (SEG). If you don’t already have an export MPAN, they will apply to your DNO for one to be allocated. This is different from your import / supply MPAN that appears on your bills. It allows your energy company to get smart meter readings for export from [Smart DCC](https://www.smartdcc.co.uk/). This process should only take a week or so, but recently, people applying for export have been reporting longer delays. You can’t be paid for export until you receive this.

When everything is setup, your energy supplier will pay you for each kWh you export, normally by crediting your energy account.

## Export Limit
You may be able to see and adjust your export limit in the Fox app. This will allow you to reduce the amount that you export but should not be used to incrase your export over any limit you have been given by your grid network provider.

There is another, installer configured, setting that limits the export current and also the power rating of your inverter. Either of these will limit your export if you increase your export limit above this.

If you have an AC coupled (solar) inverter as well as a hybrid, your hybrid export limit will be applied to the total amount being generated. For example, if you are generating 5kW from an AC coupled source and your hybrid inverter export limit is set to 10kW, export from the hybrid inverter will be reduced to 5kW to keep your overall export within your set limit.

## 10 minute Grid Volt Fault
Once you are setup for export, you may find your inverter stops for 10 minutes with "10 Minute Grid Voltage Fault" displayed (or you may get Error Code 26 or 27, Grid Voltage / Frequency fault). The inverter may then reconnect but drop off again a few minutes later and keep repeating this. Why does this happen?

In the UK, the grid voltage specification is 230v AC -6% + 10% and 50Hz +/- 0.5%, giving a voltage range of between 216.2v and 253.0v and a frequency range of between 49.75Hz and 50.25Hz. To export power to the grid, the inverter has to increase it's output voltage to push power back down your supply cable into the grid. There is a small but significant resistance in the inverter wiring, circuit breakers, meters, fuses and the grid supply cable that runs to your house that the inverter has to overcome.

So, for example, if your normal grid supply voltage is at the upper limit of 250v, the inverter will need to generate a higher voltage than this. The more power you export, the higher the voltage needs to be. This can also be made worse on sunny days if other houses in your street have solar as the sun shines on all your houses at the same time and this makes the grid voltage in your shared supply cable rise even further.

Your inverter constantly monitors the grid voltage via it's connection, including the voltage it generates. For safety reasons, if this voltage exceeds a threshold, the inverter shuts down. There are many reasons for this, for example, if your grid supply cable developed a fault, the inverter might generate a dangerously high voltage that would damage the appliances in your house.

A grid voltage fault occurs when the inverter detects the average AC grid voltage is higher than allowed. It disconnects itself from the grid for 10 minutes and then tries to reconnect again. However, often the cause of the high voltage is the inverter itself pushing up the local voltage to deliver export power.

If this happens, there are number of things you can do:

+ Go to [foxesscloud](http://foxesscloud.com), Devices, Inverter, More Options and check the history for RVolt. Look for peaks and troughs outside the range 220v to 250v. You can also access this data via Energy Stats using the Parameters tab.
+ Get the cables to your inverter checked to ensure they are properly connected and tightened down
+ Contact your DNO and ask them to check your supply voltage. Ideally, this should be between 230v and 240v.
+ Change the settings on your inverter so it tolerates a higher grid voltage: Settings, On-Grid, Grid Para, Vac 10min Avg. Do not exceed 262v.
+ Set a limit on the export power the inverter is allowed to generate: Settings, On-Grid, Export Control

## Should I increase my inverter output voltage?

When you export, your inverter has to push the export power back into the grid. In order to do this, it has to get the power from inside your inverter, through you isolators, circuit breakers / RCDs, generation meter, henley block, supply meter, main fuse and back down your supply cable. All of these items add resistance to your export path and mean the inverter has to crank up the voltage above your incoming grid voltage to reverse the power flow.

Because your inverter sits on top of all your supply stuff, the internal voltage that it senses when exporting is higher than your grid voltage and this is what leads to the 10 minute grid volt fault. In practice this means, if your grid voltage is the upper end of the range, around 252v, your inverter has to go higher than this.

If you contact your DNO, they are likely to tell you they will not do anything unless you have already set your inverter to 262v. In effect, they are allowing 10v headroom for export.

This is higher than the grid supply specification that your DNO has to meet when delivering power to you but only your inverter sees this. By the time it gets to your appliances, the voltage will have dropped a bit and by the time it gets to other grid users, it will have dropped even further.

If your export pushes your voltage too high, it's your house and your appliances where you will see the problems or premature failures. There are a number of cases already where this has caused failures in EV chargers, for example. Its in your best interest to ensure your exports remain within your allowed limits.
