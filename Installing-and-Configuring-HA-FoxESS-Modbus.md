You will need to install and edit a number of files in Home Assistant to run the modbus integration. This page describes how to do this.

If you are migrating between integrations, [read this first](https://github.com/TonyM1958/HA-FoxESS-Modbus/wiki/Migrating-between-integrations).

## Install Add-ons for Home Assistant

You will need to be able to run a terminal session, view files and edit them in HA. Various add-ons are available to do this. If you haven't installed something already, Studio Code Server can do the job and that's what is used for the example screen shots here.


![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/fcfad348-839b-413a-b8be-ba1bf08d59f0)

* Go to Settings, Add-ons in Home Assistant
* Click on ADD-ON STORE and search for Studio Code Server.
* Click to select the add-on and click INSTALL
* Turn on the option to _Show in sidebar_ and click START
* Click the icon in the side bar to open Studio Code Server 
* If you want, click the Settings gear, select Themes, Colour Theme and chose a colour theme for Studio Code Server.

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/7caed6fa-d276-4a59-9e7f-a05e2e5311f9)
![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/bed21551-b2cc-4333-ab7f-87ed37787631)

## Download HA-FoxESS-Modbus files

* Open HACS and go to Integrations
* Click the three dots in the top right hand corner and select Custom repositories
* Enter the Github address of this repository: "https://github.com/TonyM1958/HA-FoxESS-Modbus" and select the category Integration. Click ADD and then X to close the Custom repositories dialgoue.
* Click EXPLORE & DOWNLOAD REPOSITORIES, search for FoxESS Community Modbus Integration and select this.
* Click DOWNLOAD, confirm the folder location and select DOWNLOAD when prompted.

## Configure the integration

* Open Studio Code Server to see the folder structure under CONFIG
* Expand custom_components, HA-FoxESS-Modbus to see the files
* HA-FoxESS-Modbus contains templates for updating configuration.yaml and secrets.yaml in your CONFIG folder

<img src="https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/c65b05f9-7b16-45d6-837f-a265f1f2a6ab.jpg" width="800">


* Open 'template_configuration.yaml'
* Select the lines containing the integration settings (shown above) and copy them to the clipboard (ctl-c)
* Open the file 'configuration.yaml' in CONFIG and paste the integration settings from the clipboard (ctl-v)
* You need to select the modbus integration for your inverter model and connection method so just the line you want to use is active. To do this, alter the lines by adding # (comment out) or removing # (uncomment) the start of the relevant lines:
  * If you have a **H1, AC or AIO inverter connected via RS485**, use 'modbusH1_RS485.yaml' for the integration (already selected in the template)
  * If you have a **H1, AC or AIO inverter connected via the LAN port**, comment out the line containing 'modbusH1_RS485.yaml' and uncomment the line containing 'modbusH1_LAN.yaml'
  * If you have a **KH inverter connected via RS485**, comment out the line containing 'modbusH1_RS485.yaml' and uncomment the line containing 'modbusKH_RS485.yaml'
  * If you have a **H3 inverter connected via RS485**, comment out the line containing 'modbusH1_RS485.yaml' and uncomment the line containing 'modbusH3_RS485.yaml'
* Save your file (ctl-s saves the file but Studio Code Server also autosaves)

<img src="https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/594e4615-c29a-476b-ad4a-487583152b22.jpg" width="800">


* If you are connecting directly to the inverter LAN port or using an RS485 to USB adapter, no connection changes are required
* If you are using an RS485 to LAN adapter, you need to configure your connection:
  * Open 'modbusH1_RS485.yaml', 'modbusKH_RS485.yaml' or 'modbusH3_RS485.yaml' (depending on which one you selected above) and configure the settings for your connection type
  * Comment out the 'USB Connection' settings (adding # to the start of each line) and uncomment the 'LAN Connection' settings (remove #) for 'type', 'host' and 'port'
  * Save your file

<img src="https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/1f7f81de-4a29-4e12-a030-990d5c1dfdd1.jpg" width="800">


* Open 'template_secrets.yaml' and copy the lines with settings to the clipboard (ctl-c)
* Open your 'secrets.yaml' file in CONFIG (create the file if it does not exist) and paste the lines from the clipboard (ctl-v)
* The USB adapter port and slave address are configured already but you can update the settings if they are different in your case
* If you connect by LAN, update 'fox_inv1_ip_address' with the IP address allocated to your RS-485 to LAN adapter or your inverter LAN port
* Save your file

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/2fdfee48-520d-44f3-bcae-5c226c742da1)


* Open 'template.yaml'
* Find the sensor 'Install Date' and update the date in quotes to your installation date (dd/mm/yyyy). This is used to work out your remaining battery life by comparing the number of battery cycles used with how old your batteries are
* Find the sensor 'Battery Specification' - this works out your default battery capacity. Set the variable c to the capacity of one battery in kWh (HV2500 = 2.45, HV2600 = 2.56, ECS2900 = 2.88, ECS4100 = 4.03, ECS4800 = 4.74). The variable n is set to the number of batteries: if you are connected via RS485, this is loaded automatically; if you are using a LAN connection, change the default value to the number of batteries you have. The result is the total capacity for your battery configuration.
* Save your file


Optionally, you may want to configure recorder to use MariaDB instead of SQLite, as this is supposed to work better as your history database size grows over time. To do this:

* Go to Settings, Add-ons and find MariaDB in the Add-On Store.
* Install and configure the add-on, creating a password for the database user. Copy your db password to the clipboard
* Open 'secrets.yaml' and update _mariadb_url_, by pasting your db password where it says _\<your password\>_
* Open 'recorder.yaml' and uncomment the line starting _db_url_ so that recorder will use Mariadb instead of SQLite
* save your files


<img src="https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/af0efe40-0d4e-4ea7-878a-023571b9a037.jpg" width="800">


* Go to Settings, Developer Tools and click CHECK CONFIGURATION to make sure your configuration is valid (if not, correct the problem)
* Click RESTART, Restart Home Asssistant, RESTART and wait for Home Assistant to reconnect and finish starting
* Go to Settings, Devices & Services, Entities and check the entities that are now available
* Click on Status to sort and view any entities that are not available. Some statistical sensors will not be available until a number of data points are available (ignore these) but some may also not be supported by your inverter / connection type so you may want to check which ones are available / not available
* You can also review the file home-assistant.log in CONFIG to check for any error messages

## Build your dashboard

* You can now add entities into your dashboard(s) so you can monitor your inverter in real time
* By default, power sensors are updated every 10 seconds, voltage and current every minute and other sensors every 5 minutes. You can change these settings in your 'secrets.yaml' file if required, although faster scanning may cause problems if you are using a W610 adapter
* Some hints on setting up dash boards are provided in [Building a Dashboard](https://github.com/TonyM1958/HA-FoxESS-Modbus/wiki/Building-a-Dashboard)

## Automations

A range of automations that use the modbus write service to update settings on the inverter are included in the file 'automations.yaml'. These cannot be copied directly to a new instance as a system specific ID is created for each automation. To copy an automation, you will need to create a new automation on your system and copy the relevant section of yaml across from the example file. An example of how to do this is provided in [Inverter Work Modes](https://github.com/TonyM1958/HA-FoxESS-Modbus/wiki/Inverter-Work-Modes#using-automation-to-change-work-modes)

## PV Output
Optionally, you can also configure updates of your generation and consumption data to pvoutput.org. Instructions for doing this are provided [here](https://github.com/TonyM1958/HA-FoxESS-Modbus/wiki/PV-Output#daily-updates). If you have installed this integration, the file 'rest_command.yaml' already exists and there are template entries for 'configuration.yaml' and 'secrets.yaml' that you can use. You will need to create and configure the automation (described above).

## Alternative Integration

If you want to use the original Stealthchesnut integration, you can use this command to download and install the files:

<code>wget -q -O - https://github.com/Stealthchesnut/HA-FoxESS-Modbus/archive/master.tar.gz | tar -xz --strip=1 --wildcards '*.yaml' -k</code>

