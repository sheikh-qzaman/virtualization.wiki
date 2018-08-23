## Install necessary packages
yum groupinstall "Virtualization Host"
## Download the .iso image
## Install from .iso using virt-install
virt-install --name centos --memory 4096 --vcpus=2,maxvcpus=4 --cpu host --cdrom /root/CentOS-7-x86_64-Minimal-1804.iso --disk size=4,format=qcow2 --network user --virt-type kvm --graphics vnc