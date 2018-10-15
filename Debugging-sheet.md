# Debugging sheet

* View offloaded entries

```
cat /sys/kernel/debug/nfp_vrouter/flowtable
```

* View NFP counters

```
watch -d /opt/netronome/libexec/nfp-vr-syscntrs.sh -z
```

* Reset NFP counters

```
/opt/netronome/libexec/nfp-vr-syscntrs.sh -c
```

* Configure virtioforwarder CPU mask

```
grep MASK /etc/default/virtioforwarder
VIRTIOFWD_CPU_MASK=2,3
```

* View virtio-forwarder process

```
ps aux | grep virtio-forwarder
```

* View virtio-forwarder stats

```
/usr/lib/virtio-forwarder/virtioforwarder_stats.py
```

