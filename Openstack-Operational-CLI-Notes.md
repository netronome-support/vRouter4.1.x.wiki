* Create a flavor
```
openstack flavor create --ram 8192 --disk 8 --vcpus 5 $FLAVOR

# add backing memory for virtio-forwarder support
openstack flavor set --property hw:mem_page_size=2048 $FLAVOR
OR
openstack flavor set --property hw:mem_page_size=1048576 $FLAVOR
```

* Import an image
```openstack image create --file $IMAGE_LOCATION --disk-format qcow2 --container-format bare --public $IMAGE```

* Create a network
```
openstack network create $NETWORK
openstack subnet create --subnet-range $PREFIX --network $NETWORK $SUBNET
```

* Create ports
```
# SRIOV direct
openstack port create --network $NETWORK --vnic-type direct $PORT_NAME

# SRIOV virtio-forwarder
openstack port create --network $NETWORK --vnic-type virtio-forwarder $PORT_NAME

# TAP
openstack port create --network $NETWORK --vnic-type normal $PORT_NAME
```

* Create a VM
```
create --flavor $FLAVOR --image $IMAGE --availability-zone=$ZONE --nic port-id=$NIC_ID $VM_NAME
```