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
/usr/libexec/virtio-forwarder/virtioforwarder_stats.py
```

* View existing flash

```
dmesg | grep BSP
```
OR
```
/opt/netronome/bin/nfp-hwinfo | grep bsp.version
```

* Upgrade flash

```
## enable cpp access

# rmmod nfp
# export NFP_SPI_LOCK_OVERRIDE=1
# export NFP_CPP_TRANSPORT=pcieuser

## write flash image to card

# /opt/netronome/bin/nfp-flash --preserve-media-overrides -w /opt/netronome/flash/flash-nic.bin
# /opt/netronome/bin/nfp-one

## to specify card in multi-card case

# /opt/netronome/bin/nfp-flash --preserve-media-overrides -w /opt/netronome/flash/flash-nic.bin -n X ## -n 1 for second card, -n 2 for third
# /opt/netronome/bin/nfp-one -n X ## -n 1 for second card, -n 2 for third

# reboot
```