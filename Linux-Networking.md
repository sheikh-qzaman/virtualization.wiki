Macvtap:

# Network Manager:
nmcli is the command line tool to edit network configurations.
## To view connections:
nmcli connection show
## To view Devices:
nmcli device [device-name]

## To change any settings, for example mtu:
nmcli d[evice] modify ens4 mtu 9216