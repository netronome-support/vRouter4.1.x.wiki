# Quick Agilio vRouter 4.1.1 Installation Guide

## Pre-Requisites

* Ubuntu 16.04.2 (Kernel 4.4.0-62)
* Agilio vRouter 4.1.x
* Minimum number of required hosts: 3



* Install Ubuntu 16.04.2 (Kernel 4.4.0-62) all the nodes in the setup

## On server-manager node

* Install server-manager
      dpkg -i contrail-server-manager-installer_4.1.0.0-8~xenial.deb

* Configure server-manager
```
cd /opt/contrail/contrail_server_manager
./setup.sh --all --smlite --hostip=<ipv4 address of host>  
```

>**NOTE:** Installation can be followed here: ``` tail -f `find /var/log/contrail/install_logs | sort -r | head -1` ``` 

* Add docker images to server-manager

```
server-manager add image -f cluster_3node.json
```

* Apply Netronome patches
```
cd ~/Netronome_R4.1_build_*
./00_create_netronome_repo.sh ocata
./01_patch_server_manager.sh ocata
./02_update_docker_images.sh ocata

service contrail-server-manager restart
```



## On Undercloud Nodes


## On Controller node

>**NOTE:** The following commands must be executed on the Controller node if not specifically stated otherwise.

* Install Java

      apt-get -y --force-yes --allow-unauthenticated install default-jre-headless

* Download & install Contrail packages

      dpkg -i contrail-install-packages_3.1.*.*_all.deb
      /opt/contrail/contrail_packages/setup.sh
      apt-get update



