tao vm: 
openstack server create --image <Images> --flavor <Flavor> --nic net-id=<ID-network>,v4-fixed-ip=<ip-ext> --nic net-id=ee4c9787-d35a-4743-917f-1c7bc9fd49c3,v4-fixed-ip=90.3.0.81 svmc-lucbui-ocata-v2.7.4-2-cms1
===========================================
config nmcli:
nmcli con add con-name eno2 ifname eno2 type ethernet ip4 10.251.213.62/24 gw4 10.251.213.1

===========================================
đổi tên hostname:
hostnamectl --transient --static set-hostname jenkins-master
===========================================
thêm ip:
openstack server add fixed ip --fixed-ip-address 91.1.0.96 svmc-lucbui-train-v2078-cms1 svmc-internal-network2
===========================================
tạo network bridge:
(brext)
sudo nmcli con add ifname bridge1 type bridge con-name bridge1
sudo nmcli con add type bridge-slave ifname eth1 master bridge1
sudo nmcli con show --active | grep "bridge1\|eth1"
sudo nmcli con modify bridge1 ipv4.addresses '90.1.0.29/24'
sudo nmcli con modify bridge1 ipv4.gateway '90.1.0.3'
sudo nmcli con modify bridge1 ipv4.method manual
sudo nmcli con up bridge1
sudo nmcli con delete eth1
============================================
thêm ip osc
1. virsh attach-interface rsosc --type bridge --source brhb --target vnet2 --model virtio
=> check lại = câu lệnh virsh domiflist <tên máy ảo>


2. ssh vào con osc
- cd vào /etc/sysconfig/network-scripts/
- copy ifcfg-eth1 => ifcfg-eth2
- uuidgen để generate ra 1 cái uuid
- edit ifcfg-eth2 điền lại 1 số cái cho chuẩn
- restart lại network = câu lệnh systemctl restart network
============================================
xóa VM:              
virsh destroy mvm
virsh undefine osc2 --remove-all-storage
============================================
giải phóng bộ nhớ:
#!/bin/bash
 
(
echo d # Delete past root partition
echo   # Partition 2 is default
echo n # Add a new partition
echo p # Primary partition
echo   # Partition number
echo   # First sector (Accept default: 1)
echo   # Last sector (Accept default: varies)
echo w # Write changes
) | sudo fdisk /dev/vda
 
partx -u /dev/vda
 
pvresize -v /dev/vda2
lvresize -r -l+100%FREE /dev/rhel/root


vi /boot/repartition.sh
========================================
tao network

# openstack network create --provider-network-type flat --provider-physical-network physnet1 linuxbridge_net
# openstack subnet create --network linuxbridge_net --subnet-range 192.168.90.0/24 linuxbridge_sub
# openstack server create --image cirros-0.3.5 --flavor m1.tiny --network linuxbridge_net vm
========================================