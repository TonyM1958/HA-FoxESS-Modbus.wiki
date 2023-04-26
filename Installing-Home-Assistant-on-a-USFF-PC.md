## Hardware
I use a Dell Optiplex 7010 USFF PC as my HA host. This has a core i5 processor, 8GB of RAM and a 128GB SSD 2.5 inch SATA drive. You can pick these up on [ebay](www.ebay.co.uk) for around £50. Find one you like and see if you can make an offer.

## Preparing the SATA drive
You need a USB to SATA adapter and a PC to prep the SATA drive. Plug the drive in and check it is recognised by Windows. Right click on Start and bring up Disk Management and you will be able to see the drive and any partitions.

You need to remove any existing partitions and create a disk with a single exFat primary partition. You can use any tools to do this. I used Command Prompt (Admin) and ran diskpart, cleaned the disk, create the primary partition and formatted this.

## Download HAOS disk image
Instructions for setting up Home Assistant on a generic x86-64 computer are [here](https://www.home-assistant.io/installation/generic-x86-64).

## Write the disk image
I found Balena Etcher did not work so you may want to just skip this bit and use the URL provided by the HA web site to download the latest HAOS image to your computer.

Now use 7Zip to decompress the image.

I then installed [win32diskimager](https://sourceforge.net/projects/win32diskimager/) and used this to write and verify the SATA drive.

## Configure the PC
You need to ensure the following are configured in the PC BIOS:

+ UEFI boot is enabled
+ Secure boot is disabled

Connect the SATA disk to the PC and power on. It should boot HAOS and display the MAC address and IP address it gets from DHCP on the screen. You should configure a DHCP reserved address so your HA host keeps the same address. You should now be able to connect to [HA](http://homeassistant.local:8123) from your PC browser and finish configuring Home Assistant.


