## View existing flash

```
# dmesg | grep BSP
```
or
```
# /opt/netronome/bin/nfp-hwinfo | grep bsp.version
```


## Upgrade flash

### Install BSP package
* Ubuntu
```
## Download and import the public key
# curl -fsSL https://deb.netronome.com/gpg/NetronomePublic.key | sudo apt-key add

## add netronome's repository
# echo "deb https://deb.netronome.com/apt stable main" > /etc/apt/sources.list.d/netronome.list

## update repository lists
# apt-get update

## install BSP
# apt-get install nfp-bsp-6000-b0
```
* CentOS/RHEL
```
## Download the public key
# wget https://rpm.netronome.com/gpg/NetronomePublic.key

## Import the public key
# rpm --import NetronomePublic.key

## add netronome's repository
# cat << 'EOF' > /etc/yum.repos.d/netronome.repo
[netronome]
name=netronome
baseurl=https://rpm.netronome.com/repos/centos
EOF

## install BSP
# yum install nfp-bsp-6000-b0
```

### Use BSP to upgrade firmware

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