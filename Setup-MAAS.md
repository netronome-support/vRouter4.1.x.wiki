# MAAS Node Setup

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

4. Configure MAAS with UI:

* Import Ubuntu16.04 image from *Images* tab
* Navigate to *Subnets* tab and create two separate subnets(mgmt and underlay)
* Enable DHCP on the networks

5. Add commissioning 00-maas-01-dagilio: (it is important that this script is executed prior to 00-maas-01-lshw)

* http://<host_ip>:5240/MAAS/commissioning-scripts/add/

6. Create tag with correct kernel command line parameters for the "agilio" compute nodes:

```maas <profile_name> tags create name='<tag_name>' comment='<a_comment>' kernel_opts='intel_iommu=on iommu=pt default_hugepagesz=2M hugepagesz=2M hugepages=<nr_hugepages>'```



- [Add agilio commissioning script, needed for consistent naming](#add-custom-commissioning-script)
- [Change curtin script on MAAS node to install the nfp driver during deployment](#add-nfp-driver-installation-to-curtin-preseeds)
- [Add the local repo to the MAAS node](#add-local-repo-to-maas)

