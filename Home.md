# Quick Agilio vRouter 4.1.1 Installation Guide

## Pre-requisites

* Ubuntu 16.04.2 (Kernel 4.4.0-62)
* Agilio vRouter 4.1.x
* Minimum number of required hosts: 3

## Re-image all nodes

* Install Ubuntu 16.04.2 (Kernel 4.4.0-62) all the nodes in the setup

## Prepare undercloud nodes
* Install dependencies
```apt-get install -y dkms python ethtool```

* Install NFP-related packages
```
tar xvf Netronome_R4.1_build_*.tar
cd ~/Netronome_R4.1_build_*/repo_setup/debs/

dpkg -i agilio-nfp-driver-dkms_*.deb ns-agilio-vrouter-udev_4.1.*.deb agilio-nic-firmware-2.0.7-1.deb
```
* Configure NFP netdevs
```
rmmod nfp
modprobe nfp
/opt/netronome/libexec/write_udev_rules.sh
cat /etc/udev/rules.d/10-netronome.udev.rules #Confirm naming rules
update-initramfs -u
```

* Configure the hosts file on each of the computes to contain the FQDNs and corresponding addresses of all of the nodes in the cluster
```
root@lizard:~# cat /etc/hosts
127.0.0.1 localhost
172.26.1.147 swordfish swordfish.netronome.com
172.26.1.141 trafgen1 trafgen1.netronome.com
172.26.1.142 trafgen3 trafgen3.netronome.com
```

* Configure the NFP netdev IPv4 addresses
```
root@lizard:~# cat /etc/network/interfaces
..
auto nfp_p0
iface nfp_p0 inet static
	address 50.0.0.1
	netmask 255.255.255.0
```

## Prepare server-manager node

* Install server-manager
     ```dpkg -i contrail-server-manager-installer_4.1.1.0-11_ubuntu-16-04ocata_all.deb```

* Configure server-manager
```
cd /opt/contrail/contrail_server_manager
./setup.sh --all --smlite --hostip=<ipv4 address of host>  
```

>**NOTE:** Installation can be followed here: ``` tail -f `find /var/log/contrail/install_logs | sort -r | head -1` ``` 

* Construct *.json configuration file to point to docker images

Configuration example file:
[cluster_swordfish.json](https://raw.githubusercontent.com/netronome-support/vRouter4.1.x/master/example%20files/cluster_swordfish.json)

>**NOTE:** Amend aforementioned *.json configuration file w/ your cluster parameters 


* Add docker images to server-manager
```
server-manager add image -f cluster_swordfish.json
```

* Setup Netronome repositories and update docker images
```
tar xvf Netronome_R4.1_build_*
cd /Netronome_R4.1_build_*
./00_setup_repos.sh ocata
./02_update_docker.sh ocata

service contrail-server-manager restart
```

* Obtain configuration example files and amend according to your setup:
[cluster_swordfish.json](https://raw.githubusercontent.com/netronome-support/vRouter4.1.x/master/example%20files/cluster_swordfish.json)
| [server_swordfish.json](https://raw.githubusercontent.com/netronome-support/vRouter4.1.x/master/example%20files/server_swordfish.json)
| [server_trafgen1.json](https://raw.githubusercontent.com/netronome-support/vRouter4.1.x/master/example%20files/server_trafgen1.json)
| [server_trafgen3.json](https://raw.githubusercontent.com/netronome-support/vRouter4.1.x/master/example%20files/server_trafgen3.json)

* Add undercloud machines to server-manager
```
server-manager add cluster -f cluster_swordfish.json
server-manager add server -f server_swordfish.json
server-manager add server -f server_trafgen1.json
server-manager add server -f server_trafgen3.json
```

* Provision cluster
```server-manager provision -F --cluster_id lizard_spock ocata```

>**NOTE:** Provisioning can be followed here: ``` tail -f /var/log/contrail-server-manager/debug.log ``` and here 
```watch server-manager status server```

* Reboot nodes and restart vRouter-Agent 
```
service contrail-vrouter-agent restart
```




