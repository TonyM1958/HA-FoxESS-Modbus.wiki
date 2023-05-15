You will need to install a number of files into Home Assistant to run the modbus integration. This page describes how to do this.

## Install Studio Code Server Add-on

* Go to Settings, Add-ons in HA
* Click on ADD-ON STORE and search for Studio Code Server. Click to select the add-on and click INSTALL
![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/663db1e9-95e0-40a6-9b42-adef7ef45142)
* Turn on the option to _Show in sidebar_ and click START

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/7caed6fa-d276-4a59-9e7f-a05e2e5311f9)
* Click the icon in the side bar to open Studio Code Server 

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/bed21551-b2cc-4333-ab7f-87ed37787631)

* optionally, click the gear and select Themes, Colour Theme and select a theme.

## Download HA-FoxESS-Modbus files

* Open Studio Code Server. By default, it opens in the HA /config folder and displays the file and folder structure

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/f9c39ec0-083f-4b09-ab12-c4f1f26431a9)

* Click the 3 bars in the top left corner, select Terminal and click New Terminal
* Copy and paste this command into the terminal window and press the enter key:
<code>
wget -q -O - https://github.com/TonyM1958/HA-FoxESS-Modbus/archive/master.tar.gz | tar -xz --strip=1 --wildcards '*.yaml' -k
</code>
* This will download files from github and place them in the folder custom_components/HA-FoxESS-Modbus
* If you already have some or all of the files, you will get an error message from tar saying file exists because the command does not over-write any existing files. If you want to download and over-write existing files, remove -k from the end of the command and run it again.

![image](https://github.com/TonyM1958/HA-FoxESS-Modbus/assets/63789168/bc184efe-80ac-4c82-83ae-7c277e078f5c)




