# Intro
This guide outlines the Juju-based deployment procedure of a hardware accelerated contrail cluster using Agilio hardware. 

## Minimum Requirements
- 1x MAAS server*
- 1x Juju controller*
- 1x Repository*
- 1x Accelerated controller
- 1x Accelerated compute equipped with Agilio SmartNIC

**Can be run inside a VM for simplicity*

# Deployment Steps
1. [Setup Local Repo](https://github.com/netronome-support/vRouter4.1.x/wiki/Agilio-vRouter-4.1.1-Deployment-Guide%5BJuju%5D#1-setup-local-repo)
2. [Setup and Configure MAAS](https://github.com/netronome-support/vRouter4.1.x/wiki/Agilio-vRouter-4.1.1-Deployment-Guide%5BJuju%5D#2-setup-and-configure-maas)
3. [Setup and Configure Juju](https://github.com/netronome-support/vRouter4.1.x/wiki/Agilio-vRouter-4.1.1-Deployment-Guide%5BJuju%5D#3-setup-and-configure-juju)
4. [Deploy Cluster](https://github.com/netronome-support/vRouter4.1.x/wiki/Agilio-vRouter-4.1.1-Deployment-Guide%5BJuju%5D#4-deploy-cluster)
5. [Create VMs](https://github.com/netronome-support/vRouter4.1.x/wiki/Agilio-vRouter-4.1.1-Deployment-Guide%5BJuju%5D#5-create-vms)

# 1) Setup Local Repo
A local apt repo is required to host the contrail, ns-agilio and patched openstack packages.

### 1.1) Patch Openstack Packages
Agilio-vrouter requires the virtio-forwarder vnic_type to be present in the openstack components. The code changes are not currently upstreamed, and the touched packages need to be patched. 

Two docker containerised build systems are provided to build the patched packages, the packages can be created by running:
- cd <path_to>/Netronome_R4.1.2_build_<build_nr>_Juju/debs/package_builder
- ./create-openstack-packages.sh

The patched-openstack-packages directory will contain the patched packages, these can be added to the local repo. 

### 1.2) Move all packages to the repo directory
```
## Find the contrail-networking-docker archive in contrail-cloud-docker_4.1.1.0-<build>-ocata_xenial.tgz(Available on the support site)

## Extract Contrail packages in /var/www/html
# mv contrail-networking-docker_4.1.1.0-<build>_xenial.tgz /var/www/html/.
# cd /var/www/html/
# tar -xzf contrail-networking-docker_4.1.1.0-<build>_xenial.tgz;
# rm contrail-networking-docker_4.1.1.0-<build>_xenial.tgz
# for i in $(ls *.tgz); do tar -xzf $i; rm $i; done

## Add Netronome packages in /var/www/html
# cd /var/www/html/
# tar -xvf Netronome_R4.1.2_build_<build_nr>_Juju.tar
# cp Netronome_R4.1.2_build_<build_nr>_Juju/debs/netronome-debs/*.deb .

## Add patched openstack packages created in step 1 to /var/www/html
# cp Netronome_R4.1.2_build_<build_nr>_Juju/debs/package_builder/patched-openstack-packages/*.deb .
```

### 1.3) Create repo
```
# apt install -y gnupg dpkg-sig rng-tools reprepro apache2
# gpg --gen-key
# gpg --armor --output vrouter_repo.key --export

# mkdir -p ubuntu/conf
# cd ubuntu/conf
 
# cat <<EOF > distributions
Origin: contrail.juniper.net
Label: contrail.juniper.net
Codename: xenial
Architectures: amd64 source
Components: main
Description: Contrail 4.1 Repository
SignWith: yes
DebOverride: override.xenial
DscOverride: override.xenial
EOF
 
# cat <<EOF > options
verbose
ask-passphrase
basedir /var/www/html/ubuntu
EOF
 
# touch override.xenial
 
# cd /var/www/html/ubuntu
# reprepro --ask-passphrase -Vb . includedeb xenial /var/www/html/*.deb

```

# 2) Setup and Configure MAAS
## 2.1) Setup a MAAS node
A maas cloud is used for the juju deployment, the knowledge to setup a maas node is therefore required to do a juju deployment of agilio-vrouter.
The MAAS node can be a VM on the same network as the machines that will be provisioned for the Contrail cluster

1. Install MAAS packages:
```apt -y install maas maas-cli juju```

2. Setup MAAS region controller:
```dpkg-reconfigure maas-region-controller```

3. Create Keys and users:
```
ssh-keygen
maas createadmin
## e.g. admin/netronome
maas-region apikey --username=admin > maas.admin.key
maas login admin http://localhost:5240/MAAS/api/2.0 - < maas.admin.key
```

## 2.2) Configure MAAS

### Configure MAAS via GUI(http://<address of MAAS server>:5240/MAAS):

* Import Ubuntu16.04 image from *Images* tab
* Navigate to *Subnets* tab and create two separate subnets(mgmt and underlay)
* Enable DHCP on the networks

#### Add custom commissioning script
The commissioning script *00-maas-01-dagilio* needs to be added to the MAAS node, this script should be executed before 00-maas-01-lshw as this script renames the nfp interfaces correctly.
This script creates udev rules to rename the agilio interfaces to nfp_pX.

The script can be found at <path_to>/Netronome_R4.1.2_build_<build_nr>_Juju/Maas-Commissioning-script/00-maas-01-dagilio and [here](https://github.com/netronome-support/vRouter4.1.x/blob/master/00-maas-01-dagilio)

Uploaded by using the MAAS-GUI:
- http://localhost:5240/MAAS/commissioning-scripts/add/

### Add nfp driver installation to curtin preseeds
The Ubuntu-16.04-ga(kernel-4.4) does not have the nfp driver and it therefore needs to be installed by using the curtin preseeds script. The following line should be added to the late_commands in /etc/maas/preseeds/curtin_userdata:

```
netronome_01_driver_add_target: curtin in-target -- bash -c ''[[ "$(lspci -Dnnd 19ee:4000)" ]] && apt-get install --quiet --assume-yes agilio-nfp-driver-dkms agilio-nic-firmware || true'
```

### Add local repo to MAAS
- Add the repository created in section 1 to MAAS under http://localhost:5240/MAAS/#/settings/repositories
- Add the public GPG key generated and exported to "vrouter_repo.key"
- Add "xenial" to Distributions "main" to Components as indicated in the figure below
- Save and enable the repository.

![repo](https://github.com/netronome-support/vRouter4.1.x/blob/master/images/vrouter_repo2.PNG)

### Add nodes to the maas environment
The nodes can be added with MAAS-GUI or the cli. Ubuntu-16.04 (Xenial) is the only OS supported by agilio-vrouter deployed with Juju. The Xenial images should therefore be imported to MAAS.

### Create accelerate-compute kernel-parameter tags
- The following kernel command line options are required by agilio-vrouter, The hugepages for the virtio-forwarder and iommu enablement for the SR-IOV passthrough. This should be done in MAAS by adding a tag with the required kernel options using the following command(Hint: Log into MAAS first as detailed in *2.1*):

```maas <profile_name> tags create name='<tag_name>' comment='<a_comment>' kernel_opts='intel_iommu=on iommu=pt default_hugepagesz=2M hugepagesz=2M hugepages=<nr_hugepages>'```

- Navigate to the "Agilio" nodes on the MAAS GUI and assign the created tag

### Specify vRouter deployment kernel
Agilio vRouter 4.1.2 requires kernel GA-16.04 to deploy, navigate to the Agilio nodes in the MAAS GUI and configure the deployment kernel per node to GA.



## 2.3) Commission Agilio machines
- Navigate to MAAS settings and specify the commissioning kernel as hwe-16.04 kernel
- Commission the machines with the Agilio *00-maas-01-dagilio* script selected


# 3) Setup and Configure Juju
## 3.1) Bootstrap juju controller

Add the machine to be used as the juju controller to MAAS and commission the machine. Add the "juju" tag to the machine.

Execute the following on the MAAS server:
1. Add a maas cloud for juju:
- juju add-cloud mymaas (select maas and enter the maas API url e.g. http://172.26.1.143:5240/MAAS/)
- juju add-credential mymaas (admin and maas.admin.key)

2. Bootstrap the juju controller:
- juju bootstrap --debug --no-gui --bootstrap-constraints tags=juju mymaas myjujucontroller


## 3.2) Juju charms

The steps to follow detail the downloading and patching of the openstack and contrail charms, to be executed on the *MAAS server*.

### contrail charm
Pull contrail charm
```git clone https://github.com/Juniper/contrail-charms```

### contrail-agent charm
Changes have been committed to the contrail-charms repo to accommodate the plugin of an external vrouter datapath.
The following config options should be added to enable the offloaded datapath:
- physical-interface: nfp_p0 or <bond name>
- wait-for-external-plugin: True

NB: agilio-vrouter only supports bonding modes: 802.3ad(mode 4) and Balance XOR(mode 2), with xmit_hash_policy of layer3+4

### charm-nova-compute
The nova-compute charm should be patched to allow the generation of the pci-whitelist for Agilio vrouter, the patch is submitted for openstack review, which should be pulled to allow successful deployment.
To pull run:
```
git clone https://git.openstack.org/openstack/charm-nova-compute
git pull https://git.openstack.org/openstack/charm-nova-compute refs/changes/76/594076/1
```

Alternatively the nova-compute charm can be manually patched with ./openstack-charm-patches/0001-agilio-vrouter-pci-passthrough-whitelist-generator-nova-compute.patch

The nova-compute charm should be deployed with the following config options for agilio-vrouter:
- ksm: "0"
- hugepages: "<nr_hugepages>" #number of hugepages specified for virtio-forwarder
- pci-passthrough-whitelist: "scan-agilio"

Remember to point your the nova-compute charm to the local version of nova-compute charm.

### Add extra source and keys to nova-cloud-controller and neutron-api charms
The patched openstack packages need to be installed in the nova-cloud-controller and neutron-api containers. If the user have a local mirror of cloud-archive:ocata repo, then the patched packages can be added to the mirror.

The nova-cloud-controller and neutron-api charms need to be patched to accommodate an extra package source for cases where the user do not have a local mirror:

This can be done by cloning the nova-cc and neutron-api charm repos and patching them:

#### For Neutron-api
```
git clone https://github.com/openstack/charm-neutron-api
patch -p1 -d charm-neutron-api < <path-to>/Netronome_R4.1.2_build_<build_nr>_Juju/openstack-charm-patches/0001-Multi-repos-neutron-api.patch
```

#### For Nova-cloud-controller
```
git clone https://github.com/openstack/charm-nova-cloud-controller
patch -p1 -d charm-nova-cloud-controller < <path-to>/Netronome_R4.1.2_build_<build_nr>_Juju/openstack-charm-patches/0001-Multi-repo-nova_cc.patch
```

### agilio-vrouter charm

The virtioforwarder cpu coremask can be set using the "virtioforwarder-coremask" config option.
```- virtioforwarder-coremask: "<core mask>"```

Relations should be added between agilio-vrouter and nova-compute, (agilio-vrouter is a subordinate charm to nova-compute) as well as agilio-vrouter and contrail-agent, (remember to set wait-for-external-plugin = True).

See the sample bundle file in the agilio-vrouter charm directory for more info.

# 4) Deploy Cluster
The accelerated contrail cluster can be deployed once the required patches are in place and the bundle file for the cluster has been created. 

### 1) Create a bundle file for the cluster:

Grab the example bundle here: [Example bundle](https://github.com/netronome-support/vRouter4.1.x/blob/master/example-docker-ocata-agilio-bundle.yaml)

Modify the parameters in the bundle as required to fit your environment e.g.
- PGP/GPG Keys
- local repo IP
- control-network IP
- physical-interface

### 2) Deploy the cluster

The cluster can be deployed by using:
- juju deploy ./bundle.yaml
- juju attach contrail-controller contrail-controller=<path_to>/contrail-controller-ubuntu16.04-4.1.1.0-<build>.tar.gz
- juju attach contrail-analytics contrail-analytics=<path_to>/contrail-analytics-ubuntu16.04-4.1.1.0-<build>.tar.gz
- juju attach contrail-analyticsdb contrail-analyticsdb=<path_to>/contrail-analyticsdb-ubuntu16.04-4.1.1.0-<build>.tar.gz

### 3) View deployment status

```juju status```

# 5) Create VMs

### Creating a Port
In order to create a port configured with an offloaded VNIC type, the Neutron vnic_type attribute in the port profile can be specified. The Contrail Web UI can also be used:

    * Log in to the Contrail web UI and navigate to:
      Configure > Networking > Ports
    * Click the + button to Create a new Port.
    * Select the Network and enter an applicable Port Name.
    * Expand the Advanced Options section.
    * Under the Port Bindings list, click on the + to add a new Key/Value pair
    * Set the Key to "vnic_type" and the value to:
        * direct (for SR-IOV passthrough)
        * virtio-forwarder (for virtio-forwarder abstraction)

### Passthrough VM (SRIOV)

#### Requirements
* Port with vnic_type = direct
* Netronome nfp driver installed on the vm image.
* The driver is provided in the agilio-nfp-driver-dkms*.deb package, which is setup in the netronome repo in an earlier step. It can also be found in the tarball directory at `debs/netronome-debs/agilio-nfp-driver-dkms*.deb`.
* CentOS 7.4 (or later) or a recent version of Ubuntu with kernel >= 4.8 will also contain the Netronome VF driver.
* When spawning an instance, instead of specifying a network, add the created port.

### Virtio-forwarder VM (virtio-forwarder)
#### Requirements
* Port with vnic_type = virtio-forwarder
* Flavour with metadata: guest memory backing ```--property hw:mem_page_size = 2048``` or ```--property hw:mem_page_size = 1048576```

When spawning a VM use a flavour with the required metadata, and use the created port instead of adding a network.

Note: A VM can have both SRIOV and virtio-forwarder ports
