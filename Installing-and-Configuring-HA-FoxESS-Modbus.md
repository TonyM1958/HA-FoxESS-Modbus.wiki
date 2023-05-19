You will need to install and edit a number of files in Home Assistant to run the modbus integration. This page describes how to do this.

If you are migrating between integrations, [read this first](https://github.com/TonyM1958/HA-FoxESS-Modbus/wiki/Migrating-between-integrations).

## Install Studio Code Server Add-on

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/663db1e9-95e0-40a6-9b42-adef7ef45142)

* Go to Settings, Add-ons in Home Assistant
* Click on ADD-ON STORE and search for Studio Code Server.
* Click to select the add-on and click INSTALL
* Turn on the option to _Show in sidebar_ and click START
* Click the icon in the side bar to open Studio Code Server 
* If you want, click the Settings gear, select Themes, Colour Theme and chose a colour theme for Studio Code Server.

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/7caed6fa-d276-4a59-9e7f-a05e2e5311f9)
![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/bed21551-b2cc-4333-ab7f-87ed37787631)


## Download HA-FoxESS-Modbus files

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/f9c39ec0-083f-4b09-ab12-c4f1f26431a9)

* Open Studio Code Server
* By default, it opens in your Home Assistant CONFIG folder and displays the file and folder structure
* Click the 3 bars in the top left corner, select Terminal and click New Terminal
* Copy and paste this command into the new terminal window:

<code>wget -q -O - https://github.com/TonyM1958/HA-FoxESS-Modbus/archive/master.tar.gz | tar -xz --strip=1 --wildcards '*.yaml' -k</code>
* Press the Enter key to run the command
* This will download an archive from github, extract the yaml files and put them in the custom_components/HA-FoxESS-Modbus folder
* If some or all of the files exist, you will get an error message (shown below). If you want to download and over-write existing files, run the command again but remove -k from the end.

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/bc184efe-80ac-4c82-83ae-7c277e078f5c)


## Configure the integration

* Open Studio Code Server to see the folder structure under CONFIG
* Expand custom_components, HA-FoxESS-Modbus to see the files
* HA-FoxESS-Modbus contains templates for updating configuration.yaml and secrets.yaml in your CONFIG folder

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/fa965f87-cbed-4987-aa72-c8782c9f328e)


* Open 'template_configuration.yaml'
* Select the lines containing the integration settings (shown above) and copy them to the clipboard (ctl-c)
* Open the file 'configuration.yaml' in CONFIG and paste the integration settings from the clipboard (ctl-v)
* If you have a single phase inverter, you will be using 'modbusH1.yaml' for the integration (already selected in the template)
* If you have a 3 phase inverter, comment out the line containing 'modbusH1.yaml' and uncomment the line containing 'modbusH3.yaml' you will be using for the integration
* Save your file (ctl-s saves the file but Studio Code Server also autosaves)

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/76f86a0f-eca0-4d25-b8a4-fda97c040d2d)

* Open 'modbusH1.yaml' or 'modbusH3.yaml' (depending on which one you selected above) and configure the settings for your connection type
* Use the USB settings with a USB adapter (configured by default, shown above)
* If you are using a LAN connection, comment out the 'USB Connection' settings (adding # to the start of each line) and uncomment the 'LAN Connection' settings (remove #) for 'type', 'host' and 'port'
* If you are connecting directly to the inverter LAN port, also uncomment the line starting 'delay: 1'.
* Save your file

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/44819f94-f314-42b6-9b7c-1a1b0a667dc7)


* Open 'template_secrets.yaml' and copy the lines with settings to the clipboard (ctl-c)
* Open your 'secrets.yaml' file in CONFIG (create the file if it does not exist) and paste the lines from the clipboard (ctl-v)
* The USB adapter port and slave address are configured already but you can update the settings if they are different in your case
* If you connect by LAN, update 'fox_inv1_ip_address' with the IP address allocated to your RS-485 to LAN adapter or your inverter LAN port
* Save your file

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/1b061360-387d-4f90-bd95-8bd434ab4f59)

* Open 'template.yaml'
* Find the sensor 'Install Date' and update the date in quotes to your installation date (dd/mm/yyyy). This is used to work out your remaining battery life by comparing the number of battery cycles used with how old your batteries are
* Find the sensor 'Battery Capacity' and the line containing _capacity = (6 * 2.56 * 0.9)_. This works out your default battery capacity, based on 90% of your specified capacity. Change the first number to the number of batteries you have installed and the second number to the capacity of each battery in kWh (HV2600 = 2.56, HV2500 = 2.45, ECS4100 = 4.03, ESC2900 = 2.88)
* Save your file


Optionally, you may want to configure recorder to use MariaDB instead of SQLite, as this is supposed to work better as your history database size grows over time. To do this:

* Go to Settings, Add-ons and find MariaDB in the Add-On Store.
* Install and configure the add-on, creating a password for the database user. Copy your db password to the clipboard
* Open 'secrets.yaml' and update _mariadb_url_, by pasting your db password where it says _\<your password\>_
* Open 'recorder.yaml' and uncomment the line starting _db_url_ so that recorder will use Mariadb instead of SQLite
* save your files


![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/af0efe40-0d4e-4ea7-878a-023571b9a037)

* Go to Settings, Developer Tools and click CHECK CONFIGURATION to make sure your configuration is valid (if not, correct the problem)
* Click RESTART, Restart Home Asssistant, RESTART and wait for Home Assistant to reconnect and finish starting
* Go to Settings, Devices & Services, Entities and check the entities that are now available
* Click on Status to sort and view any entities that are not available. Some statistical sensors will not be available until a number of data points are available (ignore these) but some may also not be supported by your inverter / connection type so you may want to check which ones are available / not available
* You can also review the file home-assistant.log in CONFIG to check for any error messages


## Build your dashboard

* You can now add entities into your dashboard(s) so you can monitor your inverter in real time
* By default, power sensors are updated every 10 seconds, voltage and current every minute and other sensors every 5 minutes. You can change these settings in your 'secrets.yaml' file if required, although faster scanning may cause problems if you are using a W610 adapter
* Some hints on setting up dash boards are provided in [Building a Dashboard](https://github.com/TonyM1958/HA-FoxESS-Modbus/wiki/Building-a-Dashboard)


## Alternative Integration

If you want to use the original Stealthchesnut integration, you can use this command to download and install the files:

<code>wget -q -O - https://github.com/Stealthchesnut/HA-FoxESS-Modbus/archive/master.tar.gz | tar -xz --strip=1 --wildcards '*.yaml' -k</code>

