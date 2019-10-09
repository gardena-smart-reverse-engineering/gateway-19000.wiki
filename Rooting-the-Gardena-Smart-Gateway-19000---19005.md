# Prepare
## Foreword
Depending on the software stage of the gateway, there is no password for the UART root user at all. But you will have to get in via UART, because ssh is disabled or set to key login only.

## Hardware
First of all you'll need to open the device. Therefore you have to remove the 4 feets on the bottom of the gateway that are glued over the screws (Torx T10). After that you can easily remove the top part and you will have access to the PCB.

Between the WiFi-Module on the left and the main processor in the middle you can find the UART in following order (top to bottom) on the 19000 gateway. The UART on the 19005 gateway is right of the RJ45 connector.
* GND (Round)
* TX (Round)
* RX (Square, Marked with 1 on the PCB)

Then attach you favorite serial-usb converter

## Software
As it is a standard UART with 115200 8N1 you can easily take minicom or any other tty tool you want.

# Rooting
## Description
If you hard reset the device via the reset button, it will copy a recovery partition over the root filesystem. After that the device will boot up, load its settings from the uboot enviroment, generating ssh-keys and then setting a random root password. If we manage to quickly login before the password is set, we are in. 

## Process
1. Remove the power plug
2. Press and hold the hard reset button on the back of the device to reset it to factory
3. Insert the power plug.
4. Wait a while and release the hard reset button, when you see the device reading / writing from nand
5. Wait a while for a login prompt
6. Quickly enter the username "root"
7. Enter the top command and wait until the ssh-key generation is done.
8. Set your desired root password
9. You are in ;)

# Enable SSH
## Description
On earlier version, there was no firewall (iptables) used on the device. A newer update installed it and blocked ssh access. If you want to reconfigure it, you can fix it yourself within ip tables or you can edit the "/usr/lib/seluxit/scripts/firewall" script and run it after modifing it.
## Process
1. Open "/usr/lib/seluxit/scripts/firewall" with vi
2. Search for "# allow ssh only if password is not set (sic!)"
3. Comment out the if statement, so it is added to the configuration.
4. Run the firewall script
5. SSH should be accessable now
