# Quick Agilio vRouter 4.1.1 Installation Guide

## Pre-Requisites

* Ubuntu 16.04.2 (Kernel 4.4.0-62)
* Agilio vRouter 4.1.x
* Minimum number of required hosts: 3

## Re-image all nodes

* Install Ubuntu 16.04.2 (Kernel 4.4.0-62) all the nodes in the setup

## Prepare Undercloud Nodes
* Install dependencies
```apt-get install -y dkms python ethtool```

* Install NFP-related packages
```
tar xvf Netronome_R4.1_build_*.tar
cd ~/Netronome_R4.1_build_*/repo_setup/debs/

dpkg -i agilio-nfp-driver-dkms_*.deb ns-agilio-vrouter-udev_4.1.*.deb agilio-nic-firmware-2.0.7-1.deb
```
* Configure NFP
```
rmmod nfp
modprobe nfp
/opt/netronome/libexec/write_udev_rules.sh
cat /etc/udev/rules.d/10-netronome.udev.rules #Confirm naming rules
update-initramfs -u
```

## Prepare server-manager node

* Install server-manager
      dpkg -i contrail-server-manager-installer_4.1.0.0-8~xenial.deb

* Configure server-manager
```
cd /opt/contrail/contrail_server_manager
./setup.sh --all --smlite --hostip=<ipv4 address of host>  
```

>**NOTE:** Installation can be followed here: ``` tail -f `find /var/log/contrail/install_logs | sort -r | head -1` ``` 

* Construct *.json configuration file

Configuration example file:
[cluster_2node.json](https://github.com/netronome-support/vRouter4.1.x/blob/master/example%20files/cluster_2node.json)

>**NOTE:** Amend aforementioned *.json configuration file w/ your cluster parameters 


* Add docker images to server-manager
```
server-manager add image -f cluster_2node.json
```

* Apply Netronome patches
```
cd ~/Netronome_R4.1_build_*
./00_create_netronome_repo.sh ocata
./01_patch_server_manager.sh ocata
./02_update_docker_images.sh ocata

service contrail-server-manager restart
```

* Add undercloud machines to server-manager
```
server-manager add cluster -f cluster_3node.json
server-manager add server -f cluster_3node.json
```

* Provision cluster
```server-manager provision -F --cluster_id lizard_spock ocata```




## On Controller node

>**NOTE:** The following commands must be executed on the Controller node if not specifically stated otherwise.

* Install Java

      apt-get -y --force-yes --allow-unauthenticated install default-jre-headless

* Download & install Contrail packages

      dpkg -i contrail-install-packages_3.1.*.*_all.deb
      /opt/contrail/contrail_packages/setup.sh
      apt-get update



