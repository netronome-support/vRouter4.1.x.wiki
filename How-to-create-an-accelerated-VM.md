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