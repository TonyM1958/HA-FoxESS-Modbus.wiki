You will need to install and edit a number of files in Home Assistant to run the modbus integration. This page describes how to do this.

## Install Studio Code Server Add-on

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/663db1e9-95e0-40a6-9b42-adef7ef45142)

* Go to Settings, Add-ons in HA
* Click on ADD-ON STORE and search for Studio Code Server. Click to select the add-on and click INSTALL
* Turn on the option to _Show in sidebar_ and click START
* Click the icon in the side bar to open Studio Code Server 
* If you want, click the Settings gear, select Themes, Colour Theme and chose a colour theme for Studio Code Server.

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/7caed6fa-d276-4a59-9e7f-a05e2e5311f9)
![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/bed21551-b2cc-4333-ab7f-87ed37787631)


## Download HA-FoxESS-Modbus files

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/f9c39ec0-083f-4b09-ab12-c4f1f26431a9)

* Open Studio Code Server. By default, it opens in the HA /config folder and displays the file and folder structure
* Click the 3 bars in the top left corner, select Terminal and click New Terminal
* Copy and paste the following command into the terminal window:

<code>wget -q -O - https://github.com/TonyM1958/HA-FoxESS-Modbus/archive/master.tar.gz | tar -xz --strip=1 --wildcards '*.yaml' -k</code>
* Press the Enter key to run the command
* This will download an archive from github, extract the yaml files and put them in your /config/custom_components/HA-FoxESS-Modbus folder
* If some or all of the files exist, you will get an error message (shown below). If you want to download and over-write existing files, run command again without -k at the end.

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/bc184efe-80ac-4c82-83ae-7c277e078f5c)

## Configure the integration

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/fa965f87-cbed-4987-aa72-c8782c9f328e)

* Open Studio Code Server to see the folder structure under CONFIG. Expand custom_components, HA-FoxESS-Modbus to see the files (shown above)
* The folder contains files with template text for updating the files configuration.yaml and secrets.yaml in your CONFIG folder

* Open tempate_configuration.yaml and copy the integration settings into your HA configuration.yaml file
* Use modbusH1.yaml for the modbus integration for single phase inverters (already selected in the template). If you have a 3 phase inverter, comment out the line containing modbusH1.yaml and uncomment the line containing modbusH3.yaml
* Save your updated configuration.yaml

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/76f86a0f-eca0-4d25-b8a4-fda97c040d2d)

* Open the file modbusH1.yaml or modbusH3.yaml (depending on which one you selected) and configure the settings for your connection type: use the USB settings with a USB adapter (as shown above). Alternatively, if you are using a LAN connection, comment out the USB Connection settings (adding # to the start of each line) and uncomment the LAN Connection settings (remove #) for 'type', 'host' and 'port'. If you are connecting directly to the inverter LAN port, also uncomment the line starting 'delay'.
* Save your modbusHx.yaml file

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/44819f94-f314-42b6-9b7c-1a1b0a667dc7)

* Open template_secrets.yaml and copy the settings into your HA secrets.yaml file (or create the file secrets.yaml in CONFIG if it does not exist)
* Update your secrets.yaml with your IP address details or USB adapter port if required

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/1b061360-387d-4f90-bd95-8bd434ab4f59)

* Open template.yaml
* Find the sensor 'Install Date' and update the date in quotes to your installation date. This value is used when calculating the remaining battery life.
* Find the line containing _capacity = (6 * 2.56 * 0.9)_ in the sensor 'Battery Capacity'. This sets your default battery capacity - change the numbers to refelct your configuration: set the first number to the number of batteries you have installed and the second number to the capacity of eacb battery in kWh (HV2600 = 2.56, HV2500 = 2.45, ECS4100 = 4.03, ESC2900 = 2.88).

Optionally, if you want to configure recorder to use MariaDB instead of SQLite:

* Go to Settings, Add-ons and find MariaDB in the Add-On Store.
* Install and configure the add-on, making a note of your db password.
* Open your secrets.yaml file and update _mariadb_url_, replacing _\<your password\>_ with your db password
* Open recorder.yaml and uncomment the line starting _db_url_ 
* save your files


![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/af0efe40-0d4e-4ea7-878a-023571b9a037)

* Go to Settings, Developer Tools and check your configuration is valid (if not, correct the problem) and then Restart HA
* Go to Settings / Devices & Services / Entities and check the entities that are now available.
* Add the required entities to your dashboard(s). See link.



