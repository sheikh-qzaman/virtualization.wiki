###  DPDK bridge
```
ovs-vsctl add-br svc-br -- set bridge svc-br datapath_type=netdev
```
### vhost-user port to bridge
```
ovs-vsctl add-port svc-dpdk-br svc1 -- set Interface svc1 type=dpdkvhostuser -- set Interface svc1 mtu_request=9216
```