# 1. U-Boot

By default U-Boot starts w/o networking enabled: to enable

    setenv ethact=ravb

Unset the following if set:

    bootargs

#2 Installing Ubuntu 17.04 as DomU's guest

This is based on [Xen/Ubuntu documentation](https://help.ubuntu.com/community/Xen)

Note! It is assumed that you have partitioned your memory card as described [here](https://github.com/xen-troops/manifests/wiki). All the below is for Dom0.

## 2.1. Download network installer

    mkdir -p /var/lib/xen/images/ubuntu-netboot/17.04
    cd /var/lib/xen/images/ubuntu-netboot/17.04
    wget http://ports.ubuntu.com/ubuntu-ports/dists/zesty/main/installer-arm64/current/images/netboot/ubuntu-installer/arm64/linux
    wget http://ports.ubuntu.com/ubuntu-ports/dists/zesty/main/installer-arm64/current/images/netboot/ubuntu-installer/arm64/initrd.gz


