# 1. U-Boot

By default U-Boot starts w/o networking enabled: to enable

    setenv ethact=ravb

Unset the following if set:

    bootargs

#2. Installing Ubuntu 17.04 as DomU's guest

This is based on [Xen/Ubuntu documentation](https://help.ubuntu.com/community/Xen)

Note! It is assumed that you have partitioned your memory card as described [here](https://github.com/xen-troops/manifests/wiki). All the below is for Dom0.

## 2.1. Download network installer

    mkdir -p /var/lib/xen/images/ubuntu-netboot/17.04
    cd /var/lib/xen/images/ubuntu-netboot/17.04
    wget http://ports.ubuntu.com/ubuntu-ports/dists/zesty/main/installer-arm64/current/images/netboot/ubuntu-installer/arm64/linux
    wget http://ports.ubuntu.com/ubuntu-ports/dists/zesty/main/installer-arm64/current/images/netboot/ubuntu-installer/arm64/initrd.gz

## 2.2. Create DomU configuration file:

    vi /etc/xen/domu.cfg

and put:

    # =====================================================================
    # Example PV Linux guest configuration
    # =====================================================================
    #
    # This is a fairly minimal example of what is required for a
    # Paravirtualised Linux guest. For a more complete guide see xl.cfg(5)

    # Guest name
    name = "DomU"

    # 128-bit UUID for the domain as a hexadecimal number.
    # Use "uuidgen" to generate one if required.
    # The default behavior is to generate a new UUID each time the guest is started.
    #uuid = "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"

    # Kernel image to boot
    kernel = "/var/lib/xen/images/ubuntu-netboot/17.04/linux"
    ramdisk = "/var/lib/xen/images/ubuntu-netboot/17.04/initrd.gz"
    #kernel = "/home/root/nfs/rcar/m3-domu/build/kernel/arch/arm64/boot/Image"

    # Ramdisk (optional)
    #ramdisk = "/boot/initrd.gz"

    # Kernel command line options
    extra = "console=hvc0"
    #extra = "root=/dev/xvda2 console=hvc0"

    # Initial memory allocation (MB)
    memory = 1024

    # Maximum memory (MB)
    # If this is greater than `memory' then the slack will start ballooned
    # (this assumes guest kernel support for ballooning)
    #maxmem = 512

    # Number of VCPUS
    vcpus = 4

    # Network devices
    # A list of 'vifspec' entries as described in
    # docs/misc/xl-network-configuration.markdown
    vif = [ 'bridge=xenbr0,mac=08:00:27:ff:cb:cd' ]

    # Disk Devices
    # A list of `diskspec' entries as described in
    # docs/misc/xl-disk-configuration.txt
    disk = [ '/dev/mmcblk1p2,raw,xvda,rw' ]

    on_crash = 'preserve'

## 2.3. Start guest

    xl create -c /etc/xen/domu.cfg

and follow installer's instructions.

## 2.4. After install steps

### 2.4.1. Modify domu.cfg:
- comment out

    kernel = "/var/lib/xen/images/ubuntu-netboot/17.04/linux"
    ramdisk = "/var/lib/xen/images/ubuntu-netboot/17.04/initrd.gz"
    extra = "console=hvc0"

- uncomment and point to the kernel of your choice

    kernel = "/home/root/nfs/rcar/m3-domu/build/kernel/arch/arm64/boot/Image"
    extra = "root=/dev/xvda2 console=hvc0"

Unjoy