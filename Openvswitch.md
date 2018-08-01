# Useful Commands:
* List all switches: ovs-vsctl show
* List flow: ovs-ofctl show <bridge-name>
* dump flows: ovs-ofctl dump-flows br1
# Setting up a bridge with WAN connectivity:
* Create a bridge: ovs-vsctl add-br wan-br
* Create ifcfg file: /etc/sysconfig/network-scripts/ifcfg-wan-br
```
DEVICE=wan-br
TYPE=OVSBridge
ONBOOT=yes
BOOTPROTO=none
NM_CONTROLLED=no
DELAY=0
ZONE=public
```
# Create a virsh network:
wan-net.xml
```
<network>
<name>wan-net</name>
<forward mode='bridge'/>
<bridge name='wan-br'/>
<virtualport type='openvswitch'/>
</network>
```
Add the network to libvirt
```
virsh net-define wan-net.xml
virsh net-start wan-net
virsh net-autostart wan-net
```