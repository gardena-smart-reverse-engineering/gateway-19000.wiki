# Prepare
## Foreword
Depending on the software stage of the gateway, there is no password for the UART root user at all. But you will have to get in via UART, because ssh is disabled or set to key login only. Currently you need to root the 19000 gateway, the 19005 is already prerooted by factory.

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
On earlier version, there was no firewall (iptables) used on the device. A newer update installed it and blocked ssh access. If you want to reconfigure it, you can fix it yourself within ip tables or you can edit the "/usr/lib/seluxit/scripts/firewall" script and run it after modifing it. In version 1.7.1 doesn't exist anymore but ssh is disabled. 
## Process disable Firewall
1. Open "/usr/lib/seluxit/scripts/firewall" with vi
2. Search for "# allow ssh only if password is not set (sic!)"
3. Comment out the if statement, so it is added to the configuration.
4. Run the firewall script
5. SSH should be accessable now

## Process enable ssh

# Afterword
## UART Message / MOTD v3.3.1
> Dear customer
> You can login to your GARDENA smart Gateway with user 'root' without a password. Please understand that by doing so, you will void your warranty. If anything breaks, you can try to do a factory reset (hold the reset button while powering on the gateway); however if that does not resolve the problem, customer support will not be able to help. Please refrain from contacting customer support as this will cause us to lock down future devices in the long run. For questions regarding open source, please contact smart.open.source@husqvarnagroup.com.

> GARDENA smart Gateway 3.3.1 GARDENA- ttyS0
>
> GARDENA- login: root

> You can find the open source parts of the software for this product on GitHub [1] (this does not include the proprietary packages, which are needed to operate the gateway in the GARDENA smart system).

> Please be aware that any modification to your gateway, in particular a modification of U-Boot, may permanently brick your device and is not covered by warranty.

> Happy hacking!

> P.S. Interested in tinkering with GARDENA products full-time? Get in touch with us at jobs@hqv.ch to find out about currently open developer positions!

## SSH Backdoor
SSH is **NOT** blocked by a firewall.

In ~/.ssh/authorized_keys there is a ssh-key preinstalled by gardena. This way anyone with the fitting private key may access your device from your network or over the established VPN to Gardena. 

### shell 1.7.1 / webinterface 1.1.9 (19000)
>ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQCbVpMgAHfgDGaAelLCSCXk12xdH+o+DBn7jWGVRMuw0BgylnUKNYqC8Tlsks5YjrT1XF/+4prNw451fo34irleEnde60L1b8gXH9x0CmeqIUIUGLcPYq2Xsx6E4j8Gon0LO9GUrIHaSVUU+HpEtRwnelLDIGe7350HUg4/ZvNmQdcyWcgNz1sqURa+z8YYn2sy1BPihc8LKG1Z6IQQ1FZvVEyrjhZFVo0ZkWuzl1+Xusyvwjrz5Kp+SCmx9WPuigRy3JSukYoeYnRBnEw3LJwm1UJ/ZWNshsNsD+GCRXCGJ9a5dw2OS53Q1nb5JpPtb2KMPOlfdJyb3XRs5vSFtFm1 root@vpn

### shell 3.3.1 /  (19005)
>ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDto4kXIu0H7fikMFzdeWIHLeXsUHXGo78KlKS7vsJtdmB9mtgcCxhqCwwVXwzGvqAB6bID63fw0YbLREBFbxbIfDMUmAjcJg/yrR0TAeDdHFrjkx/Pxfa7YCTwZMd7qXDEMQ4RX0AJlAPa9Cj366mgM50srED5uvej9V/TRhWGq1TW4YMXghiGWR2MPJXh9BkkPdHUQVEQFi5DVVNKPZ+4JANc+2kmAbPl5vpVIqRUjG1Oc9/ly3/5rrljo9o9ZbqjJnPR40FOzYiItxAq9nCJu40vmCLHeucxvUAwqOn9G1jSRvsZpwdAOchaJ7CjqhxzubCOgzBD3R4mBBbBcXjD 2018-09-10-low-cost-gateway-prod