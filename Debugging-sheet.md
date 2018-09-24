# Debugging sheet

* View offloaded entries

```cat /sys/kernel/debug/nfp_vrouter/flowtable```

* View NFP counters

```watch -d /opt/netronome/libextc/nfp-vr-syscntrs.sh -z```

* Reset NFP counters

```/opt/netronome/libextc/nfp-vr-syscntrs.sh -c```

* View Virtio-forwarder stats

```/usr/libexec/virtio-forwarder/virtioforwarder_stats.py```